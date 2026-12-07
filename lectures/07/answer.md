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
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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
- STEP 4 の `cloudfront_distribution_id`：`EL1F026RH1WG5`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T02:51:26.614000+00:00 2026/12/04/[$LATEST]723aff531b874f718bbecb7b9f418f9e Using model: us.amazon.nova-lite-v1:0
2026-12-04T02:51:28.593000+00:00 2026/12/04/[$LATEST]723aff531b874f718bbecb7b9f418f9e Bedrock response: {"output": {"message": {"content": [{"text": "モデル名は具体的にどのようなモデルについてお尋ねなのか、もう少し情報が必要です。以下にいくつかの例を挙げますので、お探しのモデルがあれば教えてください：\n\n1. **人工知能モデル**:\n   - BERT\n   - GPT-3\n   - Transformer\n   - ResNet (ディープラーニングの画像モデル)\n\n2. **ハードウェアモデル**:\n   - iPhone (例: iPhone 14)\n   - MacBook (例: MacBook Pro 16インチ)\n   - PlayStation (例: PlayStation 5)\n\n3. **車のモデル**:\n   - Toyota Corolla\n   - Tesla Model 3\n   - BMW 3シリーズ\n\n4. **カメラモデル**:\n   - Canon EOS R5\n   - Nikon D850\n   - Sony Alpha a7 III\n\n5. **ロボットモデル**:\n   - Boston Dynamics Spot\n   - iRobot Roomba\n   - DJI RoboMaster\n\n具体的にどの分野のモデルについてお尋ねなのか教えてください。それにより、より正確な情報を提供できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 235, "totalTokens": 240, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T02:51:28.614000+00:00 2026/12/04/[$LATEST]723aff531b874f718bbecb7b9f418f9e REPORT RequestId: 425d6762-65eb-4557-b58a-38d6a5e37724      Duration: 3835.01 ms    Billed Duration: 4168 ms  Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 332.09 ms
```

- 気づき・疑問：Terraform を使うとインフラの構築を簡単に再現できると分かった。AWS のどの部分で課金が発生するのか疑問に思った。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2
- やったこと：
  - 基礎：動作・公開範囲・構成を確かめ、月額を試算した
  - 実装：モデルを Nova 2 Lite に変えて結果を比べ、元に戻した
  - 発展1：Gemini API に接続し、エラーの形を確かめてから元に戻した
  - 発展2：エイリアスの重み付けによる Blue/Green の切り替えを、自分で進めた 2-1 と、承認付きで AI に行わせた 2-2 で行った
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：12/4 11:51 に画面から 1 回質問し、ログで確認した
    - モデルは `us.amazon.nova-lite-v1:0`。共有ロールへの切り替えはなく、自分のアカウントの Bedrock で動いた
    - トークン数は入力 5、出力 235
    - 実行時間は 3835 ms（初回起動 332 ms を含む）。メモリは 128 MB のうち 90 MB を使った
  - 公開範囲
    - 画面の URL は誰でも開けるが、見えるのはログイン画面だけ
    - API はログインしないと 401 で拒否され、Bedrock は呼ばれない
    - サインアップはできない。ログインできるのは `allowed_emails` に書いた自分だけ
    - S3 は非公開で、CloudFront 経由でしか読めない
  - 構成（`terraform state list` で確認。全 36 リソース）

    | 役割 | リソース |
    |---|---|
    | 画面の配信 | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend["assets/index-CcxwEGk7.css"]`、`aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]` |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`、`aws_api_gateway_authorizer.cognito` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_method.options["chat"]`、`aws_api_gateway_method.options["root"]`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_integration.options["chat"]`、`aws_api_gateway_integration.options["root"]`、`aws_api_gateway_method_response.options["chat"]`、`aws_api_gateway_method_response.options["root"]`、`aws_api_gateway_integration_response.options["chat"]`、`aws_api_gateway_integration_response.options["root"]`、`aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]`、`aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod` |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
    | 回答の生成 | `aws_iam_role_policy.chat_lambda_bedrock`（Bedrock 自体は Terraform で作らない） |
    | ログ | `aws_cloudwatch_log_group.chat_lambda` |

  - 月額試算
    - 前提：月 20,000 回、1 回あたり入力 5・出力 235 トークン
    - 単価（Nova Lite）：入力 $0.06、出力 $0.24（100 万トークンあたり）
    - 20,000 × (5 × 0.06 + 235 × 0.24) / 1,000,000 ≈ **$1.13 / 月**
    - 金額のほとんどは出力。会話が続くと入力が増えるが、1 回 2,000 トークンでも $2.4 増える程度
- AI ツールを使った箇所と、自分で確かめた範囲：仕様書に沿ったコマンドの実行やコードの貼り付けといった単純作業は AI ツールを使い、判断や考察が必要な部分は出力を自分で確かめながらまとめた。
- 気づき・疑問：モデルの単価が安いため月2万回でも1ドル程度に収まったが、会話が長引くときはキャッシュを活用すればさらにコストを削減できると思った。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-2-lite-v1:0` に変えた。新しい世代のモデルで、回答と料金がどう変わるかを比べるため
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` 変わるのは `aws_lambda_function.chat` の環境変数 `MODEL_ID` だけ（update in-place）

```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
        tags                           = {}
        # (32 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-2-lite-v1:0"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }
```

- 変更の前後の結果（同じ質問での違い）：「モデル名は何ですか」という同じ質問を送った

  | | 変更前（Nova Lite） | 変更後（Nova 2 Lite） |
  |---|---|---|
  | 時刻 | 12/4 11:51 | 12/4 12:47 |
  | 入力トークン | 5 | 50 |
  | 出力トークン | 235 | 512（上限） |
  | 終了理由 | `end_turn` | `max_tokens`（途中で切れた） |
  | 実行時間 | 3835 ms | 4864 ms |
  | 回答 | 分野を 5 つ挙げて、どのモデルか聞き返した | 見出しと例文つきで長く説明し、上限の 512 トークンで切れた |
  | 1 回あたりの料金 | $0.000057 | $0.0014（約 25 倍） |

  - Nova 2 Lite は入力トークンが多く（モデル側でプロンプトが加わるとみられる）、月 20,000 回なら約 $1.13 から約 $28 に増える
  - 変更後は `aws lambda invoke` で Lambda を直接呼んで確かめた
- 戻し方と、戻した結果：
  - `terraform.tfvars` の `model_id` を手で戻し、plan（`0 to add, 1 to change, 0 to destroy`、`MODEL_ID` だけ）のあとに apply した
  - 同じ質問で、ログが `Using model: us.amazon.nova-lite-v1:0`、`end_turn` に戻った

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API（`gemini-3.5-flash-lite`）。`terraform.tfvars` の `model_id` で渡した
- API の仕様（認証・リクエストとレスポンスの形）：
  - 認証：ヘッダー `x-goog-api-key`
  - リクエスト：`POST .../v1beta/models/<モデル>:generateContent`。`contents[].role`（`user`/`model`）と `contents[].parts[].text`
  - レスポンス：回答は `candidates[0].content.parts[0].text`、終了理由は `finishReason`、トークン数は `usageMetadata`
  - `index.py` の `invoke_bedrock(...)` を `urllib.request` で Gemini を呼ぶ `invoke_gemini()` に置き換え、送るときだけ `assistant` を `model` に変換し、タイムアウトは 25 秒にした
- API キーの渡し方：Terraform を通さず Secrets Manager（`simplechat/gemini-api-key`）に保存した。`lambda.tf` にはシークレットの ARN を読む `data`、そのシークレットだけを読める IAM ポリシー、環境変数 `GEMINI_SECRET_ARN` を追加し、Lambda では初回だけキーを読んで使い回すようにした
- 観測した失敗と、その原因・修正の根拠：アプリでは失敗が出なかったので、curl でわざと間違ったリクエストを送った

  | 試したこと | 結果 | 分かったこと・コードでの対応 |
  |---|---|---|
  | Bedrock の形（`content`）のまま送る | 400 `Unknown name "content" at 'contents[0]'` | 入力の形が違う。`parts` に変換する |
  | 間違った API キー | 400 `API_KEY_INVALID`（401/403 ではない） | 認証の失敗でも 400 になり、ステータスコードだけでは区別できない。エラーの本文（500 文字まで）をログに書くようにした |
  | `model_id` が Bedrock の ID のまま | 404 `models/us.amazon.nova-lite-v1:0 is not found` | tfvars の書き換えを忘れると 404 になる |
  | 役割を `assistant` のまま送る | 200（エラーにならない） | 受け付けられたが、仕様に合わせて `model` に変換した |

- 動作の結果（Lambda のログなど）：plan `1 to add, 2 to change, 0 to destroy`（IAM ポリシー、Lambda、エイリアス `live`）を apply してバージョン 3 にしたあと、画面から「モデル名は何ですか」と質問し、Gemini として回答が返った

```text
2026-12-07T03:56:50.182000+00:00 2026/12/07/[3]ca79... Using model: gemini-3.5-flash-lite
2026-12-07T03:56:51.525000+00:00 2026/12/07/[3]ca79... Gemini response: {"text": "私はGoogleによってトレーニングされた大規模言語モデルです。具体的なモデルのバージョン名やブランド名としては、「Gemini（ジェミニ）」と呼ばれています。…", "finishReason": "STOP", "usageMetadata": {"promptTokenCount": 5, "candidatesTokenCount": 38, "totalTokenCount": 43, ...}, "modelVersion": "gemini-3.5-flash-lite"}
2026-12-07T03:56:51.542000+00:00 2026/12/07/[3]ca79... REPORT ... Duration: 3237.69 ms ... Max Memory Used: 92 MB  Init Duration: 388.19 ms
```

  - 同じ質問に、Nova Lite は聞き返した（出力 235 トークン）が、Gemini は自分のモデル名を短く答えた（38 トークン）
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - `index.py` は `git restore`、`lambda.tf` は発展1 で加えた部分だけを消し（2-1 の `publish = true` は残す）、`model_id` を手で戻した
  - plan：`Plan: 0 to add, 2 to change, 1 to destroy.`（IAM ポリシーの削除、Lambda とエイリアス `live` の更新。problem.md の想定よりエイリアスの分だけ多い）
  - ログ：`[4] … Using model: us.amazon.nova-lite-v1:0`。その後の plan は `No changes.`

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：次の 3 つをすべて満たしたら切り替え、1 つでも満たさなければ切り戻す
  - Green のエラー（ログの `Error:` の行）が 0 件
  - Green の応答時間の平均（`REPORT` の `Duration`。コールドスタートの行は除く）が、Blue の平均の 1.5 倍を超えない
  - Green の出力トークン数の平均（`usage.outputTokens`）が、Blue の平均の 2 倍を超えない（料金が増えすぎない）
  - 注：基準を書いたのは Green の適用後になった
- 2-1 Green の変更：`model_id` を nova-lite から nova-micro に変えた。Blue はバージョン 4、Green はバージョン 5
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.` 以前の作業でバージョン 1〜4 があったため、最初のバージョンは 4

```text
  # aws_api_gateway_deployment.chatbot must be replaced
+/- resource "aws_api_gateway_deployment" "chatbot" {
      ~ id           = "4j3s40" -> (known after apply)
      ~ triggers     = {
          - "redeployment" = "b9992a4e99d819a4164a8e5c68093f6b0fabe5e1"
        } -> (known after apply) # forces replacement
        # (3 unchanged attributes hidden)
    }

  # aws_api_gateway_integration.chat_post will be updated in-place
  ~ resource "aws_api_gateway_integration" "chat_post" {
      ~ uri                     = "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat/invocations" -> (known after apply)
        # (18 unchanged attributes hidden)
    }

  # aws_api_gateway_stage.prod will be updated in-place
  ~ resource "aws_api_gateway_stage" "prod" {
      ~ deployment_id         = "4j3s40" -> (known after apply)
        # (15 unchanged attributes hidden)
    }

  # aws_lambda_alias.live will be created
  + resource "aws_lambda_alias" "live" {
      + function_name    = "simplechat-chat"
      + function_version = (known after apply)
      + name             = "live"
      ...
    }

  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
      ~ publish                        = false -> true
      ~ version                        = "4" -> (known after apply)
        # (28 unchanged attributes hidden)
    }

  # aws_lambda_permission.api_gateway must be replaced
-/+ resource "aws_lambda_permission" "api_gateway" {
      + qualifier           = "live" # forces replacement
        # (6 unchanged attributes hidden)
    }

Plan: 3 to add, 3 to change, 2 to destroy.
```

  - カナリア（`stable_version = "4"`、`canary_weight = 0.1`）：`Plan: 0 to add, 2 to change, 0 to destroy.`

```text
  # aws_lambda_alias.live will be updated in-place
  ~ resource "aws_lambda_alias" "live" {
        id               = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:live"
      + routing_config {
          + additional_version_weights = (known after apply)
        }
    }

  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
      ~ version                        = "4" -> (known after apply)
      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                # (1 unchanged element hidden)
            }
        }
    }

Plan: 0 to add, 2 to change, 0 to destroy.
```
  - 切り替え（`stable_version = "5"`、`canary_weight = 0`）：`Plan: 0 to add, 1 to change, 0 to destroy.`

```text
  # aws_lambda_alias.live will be updated in-place
  ~ resource "aws_lambda_alias" "live" {
      ~ function_version = "4" -> "5"
        id               = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:live"
        name             = "live"
        # (5 unchanged attributes hidden)

      - routing_config {
          - additional_version_weights = {
              - "5" = 0.1
            } -> null
        }
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

  - 切り戻し（`stable_version = "4"`）：`Plan: 0 to add, 1 to change, 0 to destroy.`

```text
  # aws_lambda_alias.live will be updated in-place
  ~ resource "aws_lambda_alias" "live" {
      ~ function_version = "5" -> "4"
        id               = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:live"
        name             = "live"
        # (5 unchanged attributes hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：`live` を 30 回呼んだ

  | | Blue（バージョン 4、nova-lite） | Green（バージョン 5、nova-micro） |
  |---|---|---|
  | 回数 | 26 | 4 |
  | エラー | 0 | 0 |
  | 応答時間の平均（コールドスタートを除く） | 613 ms（25 件。398〜1189 ms） | 517 ms（3 件。362〜805 ms） |
  | コールドスタート（`Init Duration` がある行） | 2895 ms | 2455 ms |
  | 終了理由 | すべて `end_turn` | すべて `end_turn` |
  | 出力トークン | 平均 71（50〜197） | 31〜32 |

```text
2026-12-07T04:41:29.210000+00:00 2026/12/07/[5]4623... Using model: us.amazon.nova-micro-v1:0
2026-12-07T04:41:30.013000+00:00 2026/12/07/[5]4623... Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? Whether you have a question, need information, or just want to chat, I'm here to help."}], ...}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 32, ...}}
2026-12-07T04:41:30.015000+00:00 2026/12/07/[5]4623... REPORT ... Duration: 804.77 ms ...
2026-12-07T04:41:33.560000+00:00 2026/12/07/[4]1a9b... Using model: us.amazon.nova-lite-v1:0
2026-12-07T04:41:34.027000+00:00 2026/12/07/[4]1a9b... Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need information on a particular topic, feel free to let me know. ..."}], ...}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 52, ...}}
2026-12-07T04:41:34.029000+00:00 2026/12/07/[4]1a9b... REPORT ... Duration: 468.83 ms ...
```

- 2-1 切り替えたか、切り戻したか、その理由：エラー 0 件、応答時間 0.84 倍、出力トークン 0.45 倍で、3 つとも基準を満たしたので切り替えた。切り替え後は 30 回ともバージョン 5 が答えた
- 2-1 切り戻しにかかった時間：`time terraform apply day7.tfplan` で `real 0m13.133s`。エイリアスの変更自体は 1 秒で、残りは state のロックや更新の時間
  - 切り戻し後は `model_id` が nova-micro のままでも、30 回ともバージョン 4（nova-lite）が答えた
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - `aws lambda update-alias --function-name "${FN}" --name live --function-version 5` でエイリアスを直接 5 に向けると、plan にずれが出た

```text
  # aws_lambda_alias.live will be updated in-place
  ~ resource "aws_lambda_alias" "live" {
      ~ function_version = "5" -> "4"
        id               = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:live"
        name             = "live"
        # (5 unchanged attributes hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

  - 実物に合わせた：`stable_version = "5"` に書き換え、plan が `No changes.` になることを確かめた
  - 理由：手動の切り替えはそのときの判断の結果であり、コードを直さないと次の apply で気付かないうちに元へ戻ってしまう。手動の操作は速いが plan を通らず記録も残らないため、後で必ずコードと実物をそろえる
- 2-2 使った AI と、指示（貼り付け）：Claude Code（Claude Opus 5.5）を使った

```text
simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。

Green の変更：index.py の maxTokens を 16 にする
判断の基準：エラーが 0 件、応答時間が Blue の 2 倍を超えない、回答が途中で切れない

次のルールを必ず守ってください。
- 次の 3 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない
  1. Green を出す terraform apply の前（plan の結果を報告する）
  2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間を表にし、切り替えか切り戻しかを、理由とともに提案する）
  3. 切り替え（または切り戻し）の terraform apply の前
- terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
- terraform destroy、terraform state のコマンド、force-unlock、AWS の設定の変更はしない
- 変更してよいファイルは terraform.tfvars と、Green の変更に必要なファイルだけ
- アカウント ID・メールアドレス・トークンを報告に書かない
- 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
- 質問や承認は AskUserQuestion のツールで行う
```

- 2-2 ① デプロイの報告と、自分の判断：
  - 報告：変更前の plan は `No changes.` だった。`index.py` の `maxTokens` を 16 に、`canary_weight` を 0.1 にした plan は `Plan: 0 to add, 2 to change, 0 to destroy.`（Lambda の新しいバージョンと、エイリアスの `routing_config`。削除・置き換えなし）
  - 判断：想定どおりなので承認した。Green はバージョン 6
- 2-2 ② カナリアの状況の報告と、自分の判断：
  - 報告（`live` を 30 回呼んだ結果）：

| バージョン | 回数 | エラー | 応答時間の平均（コールドスタートを除く） | stopReason | 出力トークン |
|---|---|---|---|---|---|
| 5（Blue：maxTokens 512） | 26 | 0 | 404 ms | end_turn 26 件 | 31〜57 |
| 6（Green：maxTokens 16） | 4 | 0 | 407 ms | max_tokens 4 件 | 16 |

```text
2026-12-07T05:07:06.092000+00:00 2026/12/07/[6]d995... Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? Whether you have a question, need"}], ...}, "stopReason": "max_tokens", "usage": {"inputTokens": 1, "outputTokens": 16, ...}}
```

  - AI の提案：エラーと応答時間は基準を満たすが、すべて `max_tokens` で回答が途中で切れているため切り戻し
  - 判断：承認した。4 件とも同じ切れ方で原因も明らかなので、追加の呼び出しは不要とした
- 2-2 ③ 切り替えの報告と、自分の判断：
  - 報告：`canary_weight = 0` にした plan は `Plan: 0 to add, 1 to change, 0 to destroy.`（エイリアスから `"6" = 0.1` を消すだけ）

```text
  # aws_lambda_alias.live will be updated in-place
  ~ resource "aws_lambda_alias" "live" {
        id               = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:live"
        name             = "live"
        # (6 unchanged attributes hidden)

      - routing_config {
          - additional_version_weights = {
              - "6" = 0.1
            } -> null
        }
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

  - 判断：承認した。適用後は 30 回ともバージョン 5 が答え、plan は `No changes.`
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - ルールに反した動きはなかった。3 か所で止まり、apply には承認した plan のファイルだけを渡した
  - 2-1 では自分でコマンドを打ってログを数えたが、2-2 では集計まで AI が行い、人は表と plan を読んで判断するだけだった。判断の材料が AI の集計になるので、ログの抜き出しを報告に含めさせて確かめられるようにすることが大事だと感じた

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 37 destroyed.`（`terraform plan -destroy -out=destroy.tfplan` を確かめてから適用。基礎の 36 件とエイリアス `live`）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
  - 発展1 のシークレットも削除し、リソースが残っていないことを AWS CLI で確かめた
