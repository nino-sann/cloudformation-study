### 1. プロジェクト概要
AWS CloudFormationを使用して、本番運用を想定したWebアプリケーション基盤をInfrastructure as Codeで構築しました。  
スクールの課題で構築した環境を基に、より本番運用を想定した環境とするため、AutoScaling機能を追加実装しています。

### 2. 構成図
![構成図](/aws-study.drawio.svg)

### 3. 使用技術・AWSサービス
| カテゴリ | サービス | 
|-----------|------------|
| ネットワーク | VPC / Subnet / Route Table / Internet Gateway |
| コンピューティング | EC2 / Launch Template / AutoScaling Group |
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
- AutoScaling GroupでEC2を1〜2台の範囲でスケール(CPU使用率を20%ターゲット)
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
1. コンソール画面からCloud Formationを選択
2. スタックの削除を選択
3. 実行

### 9. 構築時のハマりポイント
CloudWatch Alarmの設定をした際に、データ不足となり、なかなか意図した挙動となりませんでした。  
公式ドキュメントを再度確認したところ、AutoScaling Groupのメトリクスの収集が、デフォルトでは無効となっており、有効化されていないことが原因でした。  
CloudFormationで有効化したところ、アラート状態となった時にSNSで配信されるという意図した挙動になりました。  
公式ドキュメントを確認する大切さを実感しました。

### 10. 工夫した点
- CloudWatch Alarmの監視対象をASG単位に設定
  スクールの課題で環境を構築した際は、単一EC2インスタンスを監視対象としていましたが、AutoScaling機能を追加したので、監視対象をASGに変更しました。  
  また、AutoScalingGroupName Dimensionを使用することで、スケールアウト後も監視が継続される設計にしました。 
- LaunchTemplateを使用したEC2の管理
  EC2を直接定義せず、LaunchTemplate+AutoScaling Groupの構成にすることで、AMI更新やインスタンス設定変更をテンプレート側で一元管理できるようにしました。

### 11. 改善点
- HTTPS対応：ACMを使ったSSL証明書の導入とALBリスナーの443番ポート化

