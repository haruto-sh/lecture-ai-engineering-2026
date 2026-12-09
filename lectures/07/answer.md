# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2B9T1WFO1BEWV`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-09T12:26:04.589000+00:00 Using model: us.amazon.nova-lite-v1:0
2026-12-09T12:26:08.160000+00:00 Bedrock response: [応答本文を省略; stopReason=max_tokens, inputTokens=237, outputTokens=512, totalTokens=749]
2026-12-09T12:26:08.162000+00:00 REPORT RequestId: <REDACTED> Duration: 3573.68 ms Billed Duration: 3574 ms Memory Size: 128 MB Max Memory Used: 90 MB
```

- 気づき・疑問：ログイン前の API は `401` になり、認証が働いていることを確認できた。Lambda のログから使用モデル・トークン数・実行時間を確認できた。最後の質問は `max_tokens` で終了していた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：初回デプロイを行い、ログインして質問を送り、未ログインでの API 呼び出しと Lambda のログを確認した。
- 基礎の記録：
  - 動作：2026-12-09 12:26 UTC のログで、モデル `us.amazon.nova-lite-v1:0`、入力 237 トークン、出力 512 トークン、実行時間 3573.68 ms を確認した。応答は `max_tokens` で終了した。
  - 公開範囲：画面は CloudFront 経由でインターネットから開けるが、ログインできるのは `allowed_emails` に登録した利用者だけで、画面からのサインアップはできない。API もインターネットから到達できるが、Cognito の認証トークンが必要で、未ログインの呼び出しは `HTTP/2 401` になった。URL は記載しない。
  - 構成：画面配信は `aws_cloudfront_distribution.website`、画面ファイルは `aws_s3_bucket.website` と `aws_s3_object`、認証は `aws_cognito_user_pool.chatbot`・`aws_cognito_user.allowed[0]`・`aws_cognito_user_pool_client.chatbot`、API は `aws_api_gateway_rest_api.chatbot`・`aws_api_gateway_resource.chat`・`aws_api_gateway_authorizer.cognito`、処理は `aws_lambda_function.chat`、モデル呼び出し権限は `aws_iam_role_policy.chat_lambda_bedrock`、ログは `aws_cloudwatch_log_group.chat_lambda` が担う。Terraform state の保存用 S3 バケットはアプリ用リソースとは別に作成した。
  - 月額試算（推論のみ）：利用量を 100 人 × 1 日 10 回 × 20 日 = 20,000 回/月と仮定した。ログの 1 回あたり入力 237・出力 512 トークンを使い、Amazon Nova Lite の単価を入力 $0.06 / 100 万トークン、出力 $0.24 / 100 万トークンとして計算すると、20,000 × (237 × 0.06 + 512 × 0.24) ÷ 1,000,000 = **約 $2.74/月**。単価は [Amazon Bedrock の料金ページ](https://aws.amazon.com/bedrock/pricing/) を参照。無料利用枠を差し引く前の推論料金であり、Lambda・API Gateway・CloudFront・S3・CloudWatch Logs などの料金は含まない。会話履歴が長くなると入力トークン数も増える。
- AI ツールを使った箇所と、自分で確かめた範囲：AI に既存の演習記録の整理と月額試算を依頼した。記録済みの curl 結果・Lambda ログと Terraform のリソース定義を根拠としている。片付けでは AWS SSO のアカウントと state 用バケットの一致を確認し、Terraform state に管理中のリソースがないことを確認したうえで、36 リソースを削除した。
- 気づき・疑問：未ログイン時の `401` により、API Gateway が Lambda の前段で認証していることが分かった。トークン数から推論費用を見積もれる一方、会話を続けると入力トークン数が増えるため、1 回あたりの費用も一定ではない。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
