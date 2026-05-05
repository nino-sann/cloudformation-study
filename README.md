### 1. プロジェクト概要
AWS CloudFormationを使用して、本番運用を想定したWebアプリケーション基盤をInfrastructure as Codeで構築しました。  
スクールの課題で構築した環境をベースに、「単一EC2インスタンス構成では負荷増大時に対応できない」という課題を自ら定義し、Auto Scalingの導入によって解決しています。

### 2. 構成図
![構成図](./aws-study.drawio.svg)

### 3. 使用技術・AWSサービス
| カテゴリ | サービス | 
|-----------|------------|
| ネットワーク | VPC / Subnet / Route Table / Internet Gateway |
| コンピューティング | EC2 / Launch Template / Auto Scaling Group |
| ロードバランサー | ALB |
| データベース | RDS(Multi-AZ) |
| セキュリティ | WAF / Security Group |
| 監視・通知 | CloudWatch Alarm / SNS |
| Iac | CloudFormation |

### 4. インフラ構成の詳細
#### ネットワーク
- VPC(10.0.0.0/16)配下に、Public / Privateサブネットを2AZで構成
- PublicサブネットにALB・EC2を配置、PrivateサブネットにRDSを配置

#### セキュリティ
- セキュリティグループをALB用・EC2用・RDS用に分離し、最小権限を実現
- EC2へのSSHアクセスは特定IPのみ許可(/32で制限)
- RDSはPrivateサブネットに配置し、EC2セキュリティグループからの3306番ポートのみ許可
- WAFでAWSマネージドルール(共通ルールセット)を適用
- RDSパスワードはNoEcho:trueで保護

#### 可用性・スケーラビリティ
- Auto Scaling GroupでEC2を1〜2台の範囲でスケール(CPU使用率を20%ターゲット)
- RDSをMulti-AZ構成にして障害時の自動フェイルオーバーに対応
- ALBを2AZのPublicサブネットに配置して冗長化

#### 監視・通知
- CloudWatch AlarmでASGのインスタンス数を監視
- 上限(2台)に達した際にSNS経由でメール通知
- WAFのログをCloudWatch Logsに転送

### 5. デプロイパラメーター
スタック作成時に以下のパラメーターを入力します。
| パラメーター名 | 型 | 説明 |
|-----------|------------|------------|
| KeyName | KeyPair名 | EC2にSSH接続をする際に使用する既存のキーペア名 |
| RDSUserName | 文字列 | RDSマスターユーザー名 |
| RDSMasterUserPassword | 文字列(NoEcho) | RDSマスターユーザーパスワード(非表示) |
| CidrIpFromInternet | x.x.x.x/32 | EC2にSSH接続を許可するIPアドレス(/32必須) |
| MyEmailAddress | メールアドレス | CloudWatchアラーム通知の送信先 |
| EC2AMIId | AMI ID | 起動するEC2のAMI ID |

### 6. デプロイ手順
#### 前提条件
- EC2キーペアが作成済みであること
- SNSサブスクリプション確認メールを受け取れるメールアドレスが存在すること
- 使用するAMI IDを確認済みであること

#### スタックの作成
1. マネジメントコンソール画面からCloudFormationを選択
2. スタックの作成を選択
3. 作成したテンプレートをアップロードする
4. パラメーターを入力してスタックを作成

### 7. Outputs
| Output | 説明 | 
|-----------|------------|
| Private1RDSInstance | RDSインスタンスのエンドポイント |
| ApplicationLoadBalancer | ALBのDNS名(アプリへのアクセスURL) |
| SNSTopicEC2 | SNS TopicのARN |
| awsstudyVPC | VPC ID |
| WebACL | WAF WebACLのARN |
| WAFLogGroup | WAFログのロググループ名 |

### 8. 削除手順
1. コンソール画面からCloudFormationを選択
2. スタックの削除を選択して削除を実行

### 9. 構築時のハマりポイント
CloudWatch AlarmがASGのインスタンス数を監視できず、「データ不足」のまま解消されないという問題が発生しました。  
コンソールやテンプレートの設定を見直しても原因が特定できなかったため、公式ドキュメントを確認したところ、Auto Scaling Groupのグループメトリクス収集はデフォルトで無効になっており、明示的に有効化しない限りCloudWatchにデータが送信されないことが判明しました。  
CloudFormationのMetricsCollectionプロパティでメトリクス収集を有効化することで問題は解消し、意図した通りアラーム発火時にSNSメール通知が届くことを確認しました。  
公式ドキュメントを確認することの重要性を実感しました。

### 10. 工夫した点
- CloudWatch AlarmをASG単位で監視する設計に変更  
  スクールの課題では、単一EC2インスタンスをCloudWatch Alarmの監視対象としていましたが、本ポートフォリオではAuto Scalingを導入したことで、
  単一インスタンス監視では「スケールアウトで増えたインスタンスが監視対象外になる」という課題が生じることに気づきました。  
そこで監視対象をインスタンス単位からASG単位に変更し、AutoScalingGroupName Dimensionを使用することで、スケールアウト後に起動したインスタンスも含めてASG全体のメトリクスを継続的に監視できる設計にしました。
- LaunchTemplateを使用したEC2の管理  
  EC2を直接定義せず、LaunchTemplate+AutoScaling Groupの構成にすることで、AMI更新やインスタンス設定変更をテンプレート側で一元管理できるようにしました。

### 11. 改善点
- HTTPS対応  
  ACMを使ったSSL証明書の導入とALBリスナーの443番ポート化  
- テンプレートの分割  
  現在は1つのテンプレートで全リソースを管理しているため、リソースが増えるにつれて可読性・保守性が低下するという課題があります。ネットワーク層・アプリケーション層・監視層などの責務ごとにテンプレートを分割し、CloudFormationのネストされたスタックを活用することで、変更の影響範囲を限定できる構成への移行を検討しています。
