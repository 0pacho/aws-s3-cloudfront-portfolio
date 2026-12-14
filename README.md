# AWS S3 + CloudFront 静的Webサイト構築・IaC・CI/CD

## 1. プロジェクト概要

Amazon S3とAmazon CloudFrontを利用し、静的WebサイトをHTTPSで配信する環境を構築しました。

さらに、Terraformによる既存AWSリソースのIaC化と、GitHub ActionsによるCI/CDの自動化を実装しています。

AWS Certified Solutions Architect – Associate（SAA-C03）で学習した知識を実際の構築に活かすための個人学習プロジェクトです。

AWSのインフラ構築だけでなく、セキュリティ、構成管理、運用の自動化を意識して取り組みました。

## 2. AWS構成図

![AWS構成図](architecture.png)

WebサイトへのアクセスはCloudFrontを経由し、非公開のS3バケットからHTMLファイルを配信する構成です。

## 3. 使用技術

### AWS
- Amazon S3
- Amazon CloudFront
- Origin Access Control（OAC）
- AWS Identity and Access Management（IAM）
- AWS Security Token Service（STS）

### Infrastructure as Code
- Terraform
- AWS Provider
- AWS CLI

### CI/CD
- GitHub
- GitHub Actions
- OpenID Connect（OIDC）

### その他
- HTML / CSS
- GitHub Actions Workflow（YAML）

## 4. AWS環境の構築内容

1. S3バケットを作成
2. S3のパブリックアクセスをすべてブロック
3. index.htmlをアップロード
4. CloudFrontディストリビューションを作成
5. OACを設定してS3へのアクセスを制限
6. デフォルトルートオブジェクトを設定
7. HTTPからHTTPSへのリダイレクトを設定

S3を直接インターネットに公開せず、CloudFront経由で安全にWebサイトを配信する構成にしています。

## 5. 設計上の工夫

### セキュリティ

S3を直接公開せず、CloudFront経由で配信する構成にしました。

OACとS3バケットポリシーを使用して、CloudFrontからの読み取りを許可しています。

また、S3のパブリックアクセスブロックを有効化し、意図しない公開を防止しています。

### HTTPS通信

HTTPアクセスをHTTPSへリダイレクトする設定を行いました。

### 最小権限のIAM設計

GitHub ActionsからAWSへアクセスする際は、専用のIAMロールを使用しています。

IAMロールには、デプロイに必要な以下の権限のみを付与しています。

- 対象S3バケットのindex.htmlを更新する権限
- 対象CloudFrontディストリビューションのキャッシュを無効化する権限

IAMの管理権限や、AWS環境全体への管理者権限は付与していません。

## 6. TerraformによるIaC化

既存のAWS環境をTerraformで管理するため、構築済みリソースのインポートを実施しました。

### 実施内容

以下の5リソースをTerraformの管理対象に取り込みました。

1. S3バケット
2. S3パブリックアクセスブロック
3. S3バケットポリシー
4. CloudFrontディストリビューション
5. CloudFront Origin Access Control（OAC）

### Terraformの動作確認

- Terraformの初期化
- 設定ファイルの検証
- S3リソースの新規作成・削除
- 既存AWSリソースのインポート
- terraform planによる構成差分の確認

既存リソースのインポート後、terraform planで以下の結果を確認しました。

`No changes. Your infrastructure matches the configuration.`

これにより、Terraformの管理状態と実際のAWS環境に差分がないことを確認しています。

### 公開コードについて

[Terraformサンプルコード・説明](terraform/README.md)

公開しているTerraformコードは、学習成果を紹介するためのサンプルです。

実際のAWS環境を管理するTerraform設定とは区別しています。

実環境のTerraform Stateや認証情報は公開用の成果物に含めず管理しています。

## 7. GitHub ActionsによるCI/CD構築

GitHub Actionsを利用して、WebサイトのHTMLファイルをAWS S3へ自動デプロイする仕組みを構築しました。

### 自動デプロイの流れ

1. GitHubのmainブランチでindex.htmlを更新
2. GitHub Actionsが自動実行
3. HTMLファイルの基本チェックを実施
4. OIDC認証によってAWSの一時認証情報を取得
5. S3へindex.htmlをアップロード
6. CloudFrontのキャッシュ無効化を実行
7. CloudFront経由で更新されたWebサイトを配信

### 実装した機能

**① HTMLファイルのチェック**

GitHub Actionsで、HTMLファイルの存在や基本的なタグを確認する処理を実装しました。

**② OIDCによるAWS認証**

GitHub ActionsとAWS IAMをOIDCで連携しました。

長期アクセスキーをGitHubに保存せず、一時的な認証情報を使用してAWSにアクセスします。

**③ S3への自動デプロイ**

GitHubのmainブランチにあるindex.htmlが更新された場合、GitHub Actionsが自動実行されます。

AWS CLIを使用して、対象S3バケットのindex.htmlを更新します。

手動実行によるデプロイにも対応しています。

**④ CloudFrontキャッシュ無効化**

S3へのアップロード後、CloudFrontのキャッシュ無効化を自動実行します。

無効化対象は以下の2つのパスに限定しています。

- `/`
- `/index.html`

これにより、更新されたHTMLファイルをCloudFrontから配信できるようにしています。

### GitHub Actionsの設定ファイル

- [HTMLチェック](.github/workflows/check-site.yml)
- [OIDC認証確認](.github/workflows/oidc-check.yml)
- [S3自動デプロイ](.github/workflows/deploy-site.yml)

## 8. 動作確認

### AWS環境

- CloudFront経由でWebページが正常表示されることを確認
- CloudFrontのトップURLからindex.htmlが表示されることを確認
- HTTPからHTTPSへのリダイレクトを確認
- S3オブジェクトURLへの直接アクセスでAccessDeniedを確認

### Terraform

- TerraformによるS3リソースの作成・削除に成功
- 既存AWSリソース5件のインポートに成功
- terraform planで構成差分がないことを確認

### GitHub Actions・CI/CD

- HTMLチェックの手動実行に成功
- OIDCを使用したAWS認証に成功
- GitHub ActionsからS3へのアップロードに成功
- CloudFrontキャッシュ無効化の正常終了を確認
- index.html更新を契機とした自動デプロイに成功
- CloudFront経由で更新後のHTMLが反映されることを確認
- テスト用HTMLコメントの削除と再デプロイに成功

## 9. 今後の改善予定

- CloudWatchを利用した監視設定
- PythonによるAWS運用自動化
- デプロイ失敗時のロールバック手順の整備
- HTMLチェックの強化
- 構築・運用手順のドキュメント化

## 10. 備考

本リポジトリは、AWSのインフラ構築・構成管理・自動化に関する技術習得を目的とした個人学習プロジェクトです。

顧客案件として構築したものではありません。

実際にAWS環境を構築し、Terraformによる構成管理とGitHub Actionsによる自動デプロイの動作確認まで実施しています。
