# Compute
## EC2
**AWS上に仮想サーバーを構築**

## Amazon Lightsail
**低価格の事前設定されたクラウドリソースを使用して、アプリケーションとウェブサイトを構築する**

# バッチジョブ管理
## AWS Batch
**フルマネージド型バッチ処理をあらゆる規模で実行**

大規模な計算処理を実行するワークロードを整備する

| Command | Description |
| --- | --- |
|Amazon RDS|Aurora、PostgreSQL、MySQL、MariaDB、Oracle データベース、SQL Server。AWS Database Migration Service を使用すると、既存のデータベースを Amazon RDS に簡単に移行またはレプリケートできます。|

EBS
最初はフルバックアップでその後は増分バックアップ

![blog-incrementalbackup-768x254](https://user-images.githubusercontent.com/85540965/207599587-7e494ed2-804b-4fdd-bf9e-ba2b00eee6b0.png)

※参考：https://www.backstore.jp/blog/2016/08/17/differential_and_increment_backup/

# 認証
| Command | Description |
| --- | --- |
|IAM|ユーザーアクセス管理に利用するサービスです。|
|リソースグループ|複数のAWSリソースをまとめて、タスクを一度に管理および自動化できるサービスです。|
|タグ|AWS リソースを特定し、整理するために使用できるメタデータです。|
|ロール|リソースに対してアクセス権限を付与する方法です。|
|ポリシー|アクセス制御などのルールを設定する仕組みです。アカウントに対して、様々なポリシーを適用して制御することが可能です。|

# AWS クラウド財務管理サービス

| Command | Description |
| --- | --- |
|AWS のコストと使用状況レポート|サービス、料金、リソースの予約などに関するメタデータが提供されており、AWS のコストと使用状況に関する最も包括的なデータを提供します。1 時間ごとの AWS コストを示した詳細を確認することも可能です。|
|総コスト計算ツール|AWS を使用した場合に節約できるコストを見積もることができます。|
|AWSコスト管理|AWSのコスト管理系のツールが操作できるAWSマネジメントコンソールの画面です。ここでリザーブドインスタンスの購入や、AWS Cost Explorerの操作が実施できます。|
|AWS CloudTrail|ユーザーアクティビティと API 使用状況の追跡する。AWS アカウントのガバナンス、コンプライアンス、運用監査、リスク監査を行うためのサービスです。CloudTrail を使用すると、AWS インフラストラクチャ全体でアカウントアクティビティをログに記録し、継続的に監視し、保持できます。|
|CloudTrail Insights|CloudTrail から管理イベントを自動的に分析して通常の動作のベースラインを確立して、異常な動作パターンを検出した際に Insights イベントを生成して通知することができます。これによって、ベースラインとなるリソース数を超過したアクティビティを検出して、アラームを通知できます。|
|Amazon CloudWatch|AWS請求アラートを設定することができます。これは請求額全体に対するシンプルな監視と通知の機能となっており、個別に予算額を設定してアラートを通知する機能とは異なります。|
|AWS請求アラート|請求の上限額に達した場合に通知を設定するCloudWatchの機能です。これは請求額全体に対する監視と通知の機能となっており、個別に予算額を設定してアラートを通知する機能とは異なります。|
|CloudWatch Logs Insights|クラウドスケールで動作するように設計された、セットアップやメンテナンスが不要なフルマネージド型のログ分析機能です。|
|CloudWatchアラーム|AWSリソースのメトリクスに閾値を設けてアラーム通知を設定する機能です。EC2インスタンスのCPU資料率などのメトリクスに対してアラームを設定します。したがって、起動時のリソース数などの特定のアクティビティに対してアラーム通知を設定することはできません。|
|Amazon EventBridge|AWSで発生する様々なイベントや、SaaSから発生するイベントを使用して、さらに様々なAWSサービスとつなげる|
|AWS Trusted Advisor|ユーザーが利用しているAWSリソースを評価してコスト削減、パフォーマンスの向上、セキュリティの向上に向けた推奨事項を提供するサービスです。リソースをプロビジョニングするのに役立つベストプラクティスに従ったリアルタイムガイダンスを提供します。推奨項目には、コストの最適化・パフォーマンスの最適化・セキュリティの向上・耐障害性の向上 などに関するアクションが含まれます。|
|AWS Cost Explorer|AWS のコストと使用量を経時的に可視化、把握、管理。コストと使用状況を表示および分析するために使用できるツールです。Cost Explorer はメイングラフ、コストと使用状況レポート、または Cost Explorer RI レポートを使用して、使用状況とコストを確認できます。|
|AWS Budgets|AWSの予算管理を実施するサービスです。AWS Budgetsを利用して予め予算を設定して、支出が予算額を上回った場合にアラート通知を設定することができます。|
|コスト配分タグ|AWSコストと使用状況レポートに利用可能なタグを追加して、コスト分類を更に詳細化することができます。|
|AWS Billing and Cost Management|AWSアカウント内の料金請求書やAWS使用量の確認したり、発生した費用の分析や管理ができるマネジメントコンソール上のページです。これは単一のAWSアカウント内の請求状況の追跡に利用されます。|
|AWS Organizations|AWS リソースをスケーリングする際に、環境を一元管理する。EC2リザーブドインスタンス,Savings Plansをアカウント間で共有することができます。|
|AWS料金計算ツール（AWS Pricing Calculator）|見積もりツールです。|

# コンテナ
| Command | Description |
| --- | --- |
|Amazon Elastic Container Registry (ECR)|Dockerイメージを保存して管理するリポジトリサービスです。|
|AWS Fargate｜コンテナ向けサーバーレスコンピューティング。サーバーのスケーリング、パッチ適用、セキュリティ、管理などの運用上のオーバーヘッドを取り除くことができます。AWS Fargate はサーバーレスで従量制料金のコンピューティングエンジンであり、サーバーを管理することなくアプリケーションの構築に集中することができます。|
|Amazon EKS Anywhere|ユーザーが管理するインフラ環境において Kubernetes クラスターを作成および運用できるようにする Amazon EKSのデプロイオプションです。|
|Amazon ECS|Docker コンテナをサポートする拡張性とパフォーマンスに優れたコンテナオーケストレーションサービスです。これにより、コンテナ化されたアプリケーションを AWS で簡単に実行およびスケールできます。|
|Amazon ECS Anywhere|カスタマー管理のインフラストラクチャでコンテナのワークロードを簡単に実行および管理することを可能にする Amazon ECS の機能です。|

## AWS OpsWorks
**Chef や Puppet を使って運用を自動化する**

WEBアプリケーションではなく、インフラ構成の自動化に利用

| Command | Description |
| --- | --- |
|AWS Glue|フルマネージドのETLツール。※ETLとは、Extract（抽出）/Transform（変換）/Load（格納）の略で、広く使用されているデータの抽出とマイグレーションプロセスを指します。AWS Glueはデータ分析前のデータ整備に向けてデータの検出、準備、結合を行うサーバーレスなデータ統合サービスです。AWS Glue はデータ統合を容易にするために、視覚化インターフェイスとコードベースのインターフェイスの両方を提供します。

## Amazon Simple Workflow Service
コードを利用してワークフローを作成するサービスです。
Amazon SWF では、タスクはアプリケーションのコンポーネントによって実行される作業の論理ユニットを表します。アプリケーション全体にわたってタスクを調整するには、アプリケーションの論理的フローに従ったタスク間の依存関係、スケジューリング、および同時実行の管理が含まれます

## AWS Step Functions
**Lambda関数などのAWSリソースを利用したワークフローを作成するサービスです。**

Step Functions のグラフィカルコンソールでは、アプリケーションのワークフローを一連のイベント駆動ステップとして確認できます。



Snowball Edge Storage Optimized
80TBの容量

AWS Snowball 
AWS クラウドの内外に大量のデータを転送するペタバイト規模のデータ転送サービス

| Command | Description |
| --- | --- |
|Direct Connect|VPCとオンプレミス環境とを接続する専用線接続サービス|
|Amazon Polly|自然言語処理と音声識別によって、文章をリアルな音声に変換するサービスです。発話できるアプリケーションを作成できるため、全く新しいタイプの音声対応製品を構築できます。|
|Amazon Transcribe|音声をテキストに変換する文字起こしサービスです。コールセンターの通話記録など不鮮明な音声であっても文字データにすることができます。|
|Amazon Lex|音声やテキストを使用して、任意のアプリケーションに対話型インターフェイスを構築するサービスです。|
|Amazon Textract|PDFやOCRドキュメントからテキストやデータを自動抽出するテキスト抽出サービスです。|

| Command | Description |
| --- | --- |
|AWS Security Hub|すべてのAWSアカウントにおける高優先度のセキュリティアラートおよびコンプライアンス状況を包括的に確認するサービスです。AWSのセキュリティ関連サービスであるGuardDuty、Inspector、Macieやサードパーティのセキュリティアラートや検出結果をまとめて確認できます。|
|Amazon Detective|CloudTrail、VPC Flow Logs、GuardDutyのログや結果を自動的に収集し、潜在的なセキュリティの問題を調査・分析することができます。|

| Command | Description |
| --- | --- |
|Amazon CodeGuru|コードレビューを自動化して、コード品質を向上しつつ、コードレビューの実行時間を短縮してコスト削減を達成できます。|
|AWS X-Ray|アプリケーションやその基盤となるサービスの実行状況を把握し、パフォーマンスの問題やエラーの根本原因を特定して、トラブルシューティングを行うツールです。|
|Amazon Honeycode|コードの記述なしにモバイルおよびWebアプリケーションを構築できるサービスです。|
|AWS CodeArtifact|フルマネージド型のアーティファクトリポジトリサービスでありソフトウェア開発プロセスで使用されるソフトウェアパッケージを安全に保存、公開、および共有することができます。|

| Command | Description |
| --- | --- |
|Amazon SQS|フルマネージド型のメッセージキューイングサービスです。|
|Amazon API Gateway|AWS上でAPI を作成、公開、モニタリング するためのAPI管理サービスです。|
|AWS Device Farm|様々なデバイスへの対応ができているかを効率的に検証する|
|AWS Mobile Hub|モバイルアプリケーション向けにCognito、Lambda、Device Farm、PinpointなどのAWSサービスと連携してアプリケーションの構築、テスト、モニタリングを実施することができるプラットフォームです。|
|AWS Amplify|クラウド向けWEB/モバイル開発向けのJavaScript／iOS／Androidライブラリです。|
|EC2 Instance Connect|ブラウザベースのクライアント、Amazon EC2 コンソール、Amazon EC2 Instance Connect CLI、または任意の SSH クライアントによりインスタンスに接続できます。|

| Command | Description |
| --- | --- |
|AWS Migration Hub|複数の AWS およびパートナーのソリューションにまたがるアプリケーション移行の進捗状況を追跡するための情報を1カ所に集約したダッシュボードを提供します。移行にどのようなツールが使われていても、個々のアプリケーションの主要なメトリクスと進行状況を取得することができます。|
|AWS CodeStar|アプリケーションを迅速に開発および構築して AWS にデプロイするためのプロジェクトを生成して、管理するサービスです。|
|CloudEndure Migration|AWSのマイグレーションサービスの一つで、エージェント導入型の移行 / DR支援ソリューションです。|
|AWS Transfer Family|LSFTP、FTPS、FTP プロトコルを使用して、Amazon Simple Storage Service (S3) および Amazon Elastic File System (EFS) への企業間ファイル転送を実施することができます。|
|Amazon Rekognition|画像分析と動画分析をアプリケーションに簡単に追加できます。|

## 構成図
[CloudPractitioner_All_Services-ja-452473a2ca03c03ee98700c16785f4e7.pdf](https://github.com/atlas-sword/AWS/files/10239038/CloudPractitioner_All_Services-ja-452473a2ca03c03ee98700c16785f4e7.pdf)

※参考：https://moritalous.pages.dev/02a2e680204fe12c7918

https://takake-blog.com/aws-notebook/

https://security-blog-it.com/13899/
