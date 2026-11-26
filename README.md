# aws-emulator-example

[AWS Emulator](https://downloads.aws.com/aws-emulator/) (AWS サービス API のローカルエミュレータ) を使って、
実 AWS に接続せずに AWS CLI や CDK を動かすサンプル集です。

## 構成

| パス | 内容 |
| --- | --- |
| [`create-bucket.sh`](create-bucket.sh) | AWS CLI で S3 バケットを作成し、ファイルのアップロード → ダウンロードを行うシンプルなサンプル |
| [`cdk-s3/`](cdk-s3/) | S3 バケットを 1 つ作る CDK (TypeScript) プロジェクトを、エミュレータにデプロイ・テスト・削除するサンプル |
| [`.github/workflows/cdk-s3.yml`](.github/workflows/cdk-s3.yml) | GitHub Actions 上でエミュレータを起動し、`cdk-s3` をデプロイしてテストする CI |

## 前提

- AWS Emulator がインストール済みで起動していること (既定ポート `9297`。別ポートは `EMULATOR_PORT=<port>` で指定)
- AWS CLI v2
- Node.js 22 (`cdk-s3` を使う場合)

エミュレータの起動例:

```bash
aws-emulator -p 9297
```

## 使い方

### AWS CLI だけで試す

```bash
./create-bucket.sh [バケット名] [キー]   # 既定: sample-bucket / hello.txt
```

`~/.aws/emulator/<port>.env` を読み込んで AWS CLI をエミュレータに向けます。

### CDK で試す

```bash
cd cdk-s3
npm ci
npm run build && npm test
./scripts/deploy.sh                 # cdk bootstrap + cdk deploy
./scripts/test-upload-download.sh   # アップロード/ダウンロードの検証
./scripts/destroy.sh                # cdk destroy
```

詳細は [`cdk-s3/README.md`](cdk-s3/README.md) を参照してください。

## 安全対策

各スクリプトは実行前に `aws sts get-caller-identity` でアカウント ID が `000000000000`
(エミュレータ) であることを確認し、そうでなければ中断します。誤って実 AWS を操作することはありません。
