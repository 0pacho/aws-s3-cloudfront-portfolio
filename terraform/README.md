
# AWS IaC Portfolio - Terraform

## 1. 概要

AWSコンソールで手動構築したS3・CloudFront環境を、
TerraformによってIaC化した個人学習プロジェクトです。

本ディレクトリでは、同じ基本アーキテクチャを
再現するための参考コードを公開しています。

## 2. 使用技術

- Terraform
- AWS Provider
- Amazon S3
- Amazon CloudFront
- Origin Access Control（OAC）
- S3 Bucket Policy

## 3. 実施した作業

1. Terraformで練習用S3バケットを作成・削除
2. 既存S3バケットのTerraform Import
3. S3パブリックアクセスブロックのImport
4. S3バケットポリシーのImport
5. CloudFrontディストリビューションのImport
6. OACのImport
7. Terraform planで既存環境との差分を確認
8. CloudFront経由のWebサイト表示を検証

## 4. 動作確認結果

- Terraform validate：成功
- 既存5リソースのImport：成功
- 既存環境のTerraform plan：No changes
- CloudFront経由のWebサイト表示：正常
- HTTPからHTTPSへのリダイレクト：正常
- S3への直接アクセス：AccessDenied

## 5. セキュリティ

- S3のパブリックアクセスをすべてブロック
- OACでCloudFrontからS3へのアクセスを制御
- バケットポリシーで読み取り権限を制限
- Terraformのstateファイルや認証情報を公開しない

## 6. 注意事項

公開コードは基本構成を示す参考実装です。

実際の既存環境を管理しているTerraformコードや
stateファイルとは分離しています。

公開用コードのAWS環境へのデプロイは未検証です。
実行する場合は、設定と料金の確認が必要です。

## 7. 今後の改善予定

- GitHub Actionsによるデプロイ自動化
- Pythonによる運用自動化
- AWS環境の監視・通知機能

## 8. 備考

本プロジェクトは個人学習用の成果物です。
顧客案件として実施したものではありません。
