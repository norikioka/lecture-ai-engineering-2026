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
- STEP 4 の `cloudfront_distribution_id`：`E3QR7C8LRAAPB1`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`（本文は `{"message":"Unauthorized"}`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T03:49:03.433000+00:00 2026/12/05/[$LATEST]74832b3c49534d40a84bbbdbde5fc549 Using model: us.amazon.nova-lite-v1:0
2026-12-05T03:49:04.848000+00:00 2026/12/05/[$LATEST]74832b3c49534d40a84bbbdbde5fc549 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、私は最新の天気予報をリアルタイムで提供することができません。大阪の明日の天気を確認するには、以下の方法があります：\n\n1. **天気予報ウェブサイト**: 天気予報サイト（例：tenki.jp、Weather.com）にアクセスしてください。\n2. **スマートフォンの天気アプリ**: スマートフォンの天気アプリを開いて、大阪の最新の天気情報を確認してください。\n3. **ニュースチャンネル**: テレビやラジオのニュースチャンネルで天気予報をチェックしてください。\n\nこれらの方法を使えば、大阪の明日の天気を知ることができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 133, "totalTokens": 140, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T03:49:04.854000+00:00 2026/12/05/[$LATEST]74832b3c49534d40a84bbbdbde5fc549 REPORT RequestId: 6a1d9374-904c-42fe-a4ef-c9aafed93a9e	Duration: 3159.39 ms	Billed Duration: 3424 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 264.47 ms
```

- 気づき・疑問：「明日の天気、大阪」と質問し、AI がリアルタイムの天気は提供できないと答えることを確かめた。この構成は外部の情報を検索せず、モデルが学習した知識だけで答える設計なので、想定どおりの動きである。疑問：最新の情報が必要な質問に答えさせるには、Lambda で天気 API などを呼び、その結果を Bedrock への入力に加える必要があると考えるが、その場合に認証・費用・応答時間がどれだけ増えるか。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 を終え（PR #7）、ログ・`terraform state list`・料金表をもとに、基礎の 4 項目を記録した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-05 03:49:03 UTC（12:49 JST）に「明日の天気、大阪」と質問。ログの `Using model:` は `us.amazon.nova-lite-v1:0`。`usage` は入力 7・出力 133・合計 140 トークン。`REPORT` は Duration 3159.39 ms（課金 3424 ms、初回起動の Init 264.47 ms を含む）、メモリ 128 MB 中 90 MB 使用。
  - 公開範囲：画面の URL（CloudFront）は誰でも開けるが、表示されるのはログイン画面だけ。API（API Gateway の `/chat`）は Cognito のトークンがないと 401 を返し、Lambda も呼ばれない（ログインせずに `curl` で呼んで `HTTP/2 401` を確認）。サインアップの画面はなく、`allowed_emails` に入れた 1 アドレスだけがログインできる。ログインしないと、質問を送ることも回答を受け取ることもできない。
  - 構成（`terraform state list` の `data.` 以外 36 個を役割に対応づけ）：

    | 役割 | 主なリソース |
    |---|---|
    | 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`（public access block・バケットポリシー・CORS）、`aws_s3_object.index_html`・`config_js`・`frontend[...]`（CSS・JS） |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post`・`integration.chat_post`、`stage.prod`、OPTIONS と CORS の応答 |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda` |
    | 回答の生成 | `aws_iam_role_policy.chat_lambda_bedrock`（`bedrock:InvokeModel` と共有ロールへの AssumeRole だけ）、Lambda の環境変数 `MODEL_ID` |
    | ログ | `aws_cloudwatch_log_group.chat_lambda`（保持 7 日）、`aws_iam_role_policy_attachment.chat_lambda_basic` |

  - 月額試算：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月。1 回あたりの入力 7・出力 133 トークン（STEP 5 の 1 回分。会話を続けると過去の会話が入力に加わるので、入力はこれより増える）。
    - 単価（AWS Price List API、us-east-1、Nova Lite のオンデマンド）：入力 0.06 ドル／100 万トークン、出力 0.24 ドル／100 万トークン。
    - 推論の月額 = 20,000 ×（7 × 0.06 ＋ 133 × 0.24）÷ 1,000,000 ＝ **約 0.65 ドル**（ほぼ出力の分）。
    - ほかのサービス（無料利用枠を引く前、単価は Price List API）：Lambda 約 0.15 ドル（リクエスト 0.20 ドル／100 万回、実行 0.0000166667 ドル／GB 秒 × 0.125 GB × 3.424 秒 × 20,000 回）、API Gateway 約 0.07 ドル（3.50 ドル／100 万回）、Cognito 約 0.55 ドル（100 MAU × 0.0055 ドル）、CloudFront・S3・CloudWatch Logs は合わせて 0.01 ドル程度。**合計 約 1.4 ドル／月**。
    - 無料利用枠の条件（Lambda・Cognito など）は別に確かめる必要があり、この試算には含めていない。
- AI ツールを使った箇所と、自分で確かめた範囲：Claude Code（AI）が、terraform の init・plan・apply、`curl`、ログの取り出し、単価の取得、この欄の下書きを行った。自分で確かめたのは、plan の内容と費用の見積りを読んで apply を承認したこと、AWS へのログインの承認、画面でのログインと質問、回答が返ること、この欄の内容。
- 気づき・疑問：月額試算では、推論（約 0.65 ドル）と Cognito（約 0.55 ドル。質問数ではなく利用者数で決まる）で合計の大半を占め、推論の大半は出力トークンの分だった（入力 7 に対して出力 133）。費用を抑えるには、回答の長さと利用者数の見込みが効くと考える。疑問：会話を続けると過去の会話が入力に加わるため、実際の使い方で 1 回あたりの入力トークンがどこまで増えるかは、今回の 1 回の記録だけでは分からない。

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

- 片付けの状況：済（2026-12-07）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`（事前の `terraform plan -destroy` は `Plan: 0 to add, 0 to change, 36 to destroy.`）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
  - 補足：Codespaces ではなく手元の Mac（`/usr/bin/env bash` が 3.2）で実行したところ、`delete-state-bucket.sh` は state が空であることの確認までは通ったが、`list-object-versions` の `--query` の部分がエラーになり、何も削除せずに止まった。同じ処理（全 9 版と削除マーカー 4 件を削除→バケットを削除→`backend.hcl` を削除）を、手で順に実行した。
  - 残っていないことの確認（CLI、us-east-1）：S3（simplechat で始まるバケット）・CloudFront・Lambda・API Gateway・Cognito のユーザープール・CloudWatch Logs（`/aws/lambda/simplechat`）がすべて 0 件。
