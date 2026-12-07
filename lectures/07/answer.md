# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
  `Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行：
  `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：
  `E3UPRFI5GEGNHI`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
  `HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T16:39:41.552000+00:00 2026/12/06/[$LATEST]12bad4f20b9d4260b1536e0058a25f8f Using model: us.amazon.nova-lite-v1:0
2026-12-06T16:39:42.578000+00:00 2026/12/06/[$LATEST]12bad4f20b9d4260b1536e0058a25f8f Bedrock response: {"output": {"message": {"content": [{"text": "桃太郎は、日本の民話に登場する英雄で、悪い鬼を退治し、祖父母や両親を救出した後に、様々な冒険を経て成長する物語です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 46, "totalTokens": 56, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T16:39:42.592000+00:00 2026/12/06/[$LATEST]12bad4f20b9d4260b1536e0058a25f8f REPORT RequestId: 28423970-f628-495e-986d-29d4ed7e5485	Duration: 2766.42 ms	Billed Duration: 3110 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 342.73 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：演習でデプロイしたチャットアプリについて、動作と公開範囲を確認し、AWS の構成と推論料金を整理した。Lambda のモデルを Nova Micro に変えて同じ質問で比較し、Nova Lite に戻した。
- 基礎の記録
  - **動作**：2026年12月7日 01:39:42（日本時間）に、`us.amazon.nova-lite-v1:0` が桃太郎について回答した。入力 10、出力 46、合計 56 トークンで、`stopReason` は `end_turn` だった。Lambda の `Duration` は 2,766.42 ms、コールドスタートの `Init Duration` は 342.73 ms、課金対象の `Billed Duration` は 3,110 ms だった。
  - **公開範囲**：画面は URL を知っていればログイン前でも開ける。チャットの `POST /chat` には有効な Cognito の ID トークンが必要で、認証なしで送ると `HTTP/2 401` が返り、Lambda は呼ばれない。自己サインアップは無効で、講義の構成では `allowed_emails` に指定されて事前登録された利用者がログインできる。
  - **月額試算**：100 人 × 1 日 10 回 × 20 日で月 20,000 回と仮定し、1 回あたりのトークン数には演習の実測値を使った。`us-east-1` の Amazon Nova Lite のオンデマンド料金は、100 万トークンあたり入力 0.06 USD、出力 0.24 USD。`20,000 × (10 × 0.06 + 46 × 0.24) ÷ 1,000,000 = 0.2328 USD/月`。無料枠・クレジット控除前の Bedrock 推論料金で、Lambda、API Gateway、CloudFront、S3、CloudWatch Logs などの料金は別途かかる。Lambda には月 100 万リクエスト・40 万 GB 秒の無料枠がある。配布アカウントへの無料枠やクレジットの適用状況は未確認。[Amazon Bedrock 料金](https://aws.amazon.com/bedrock/pricing/) · [AWS の Nova Lite 単価の記載](https://aws.amazon.com/blogs/migration-and-modernization/migrate-your-ai-workloads-to-amazon-bedrock-with-aws-transform/) · [AWS Lambda 料金](https://aws.amazon.com/lambda/pricing/) · [AWS Free Tier の適用条件](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier.html)
- AI ツールを使った箇所と、自分で確かめた範囲：宿題では AI ツールで Terraform の構成確認、料金の出典確認と計算を行った。実装では Codex に plan の確認、適用、Lambda の呼び出し、ログの比較、復元を依頼した。
- 気づき・疑問：試算には会話履歴のない 1 回分のログを使った。会話を続けると履歴も毎回送られるので、複数ターンの利用では入力トークンの実測値がどれだけ増えるか確かめたい。

#### 構成

`terraform state list` のリソース名を Terraform の定義と照合した。

| 役割 | 対応するリソース・設定 |
| --- | --- |
| 画面の配信 | `aws_cloudfront_distribution.website`。`aws_cloudfront_origin_access_control.website` で S3 にアクセスする |
| 画面ファイルの保存 | `aws_s3_bucket.website` と `aws_s3_object.frontend` など。S3 の直接公開は `aws_s3_bucket_public_access_block.website` で防ぐ |
| 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_integration.chat_post` |
| アプリの処理 | `aws_lambda_function.chat` |
| 回答の生成 | Lambda が `MODEL_ID` で指定された Bedrock のモデルを呼び出す。Terraform では `aws_iam_role_policy.chat_lambda_bedrock` で呼び出す権限を管理する |
| ログ | `aws_cloudwatch_log_group.chat_lambda` |

Terraform の state を保存する S3 バケットは、画面ファイル用とは別にセットアップスクリプトで作成した。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：テキストの質問に対する回答の内容・長さ・実行時間を比較するため、Terraform の `model_id` を `-var` で `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に上書きした。Nova Micro は同じ `InvokeModel` の形式で呼び出せる。`us-east-1` の標準オンデマンド料金は、100 万トークンあたり入力 0.035 USD、出力 0.14 USD。[AWS の Nova Micro モデル仕様](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-micro.html) · [Nova Micro のリージョン別単価](https://www.modeleol.com/models/amazon-nova-micro#regions-and-on-demand-prices)
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。`aws_lambda_function.chat` の環境変数 `MODEL_ID` の値だけが更新され、同じ値を参照する Terraform の出力 `model_id` も変わった。保存した plan の適用後は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` と表示された。
- 変更の前後の結果（同じ質問での違い）：AWS CLI で Lambda を直接呼び出し、履歴を空にして「桃太郎の話を3行で教えてください。」を各モデルに送った。どちらも Lambda の応答は `200` で、`stopReason` は `end_turn` だった。

|  | 変更前の Nova Lite | 変更後の Nova Micro |
| --- | --- | --- |
| 入力 / 出力トークン | 12 / 94 | 12 / 52 |
| Lambda の `Duration` | 3,118.62 ms | 2,548.56 ms |
| 回答の内容 | 桃太郎の誕生から鬼退治の後までを説明した | 犬・猿・キジを挙げて1文にまとめ、回答中に英語の `spirits` が混ざった |

今回の比較ではどちらも改行がなく、指定した3行の形式には従わなかった。各モデル1回の計測で、どちらもコールドスタートがあった。復元後に同じ質問をしたときの Nova Lite の出力は163トークンで、同じモデルでも回答の長さが変わった。

- 戻し方と、戻した結果：`-var` を外し、`terraform.tfvars` の元の Nova Lite の値で plan を作成した。差分は `MODEL_ID` を Nova Lite に戻す更新1件（`Plan: 0 to add, 1 to change, 0 to destroy.`）だった。適用後に同じ質問で `200` の応答が返り、ログで `Using model: us.amazon.nova-lite-v1:0` を確認した。再度 `terraform plan` を実行すると `No changes. Your infrastructure matches the configuration.` と表示された。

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

- 片付けの状況：済（2026年12月7日、日本時間）
- 確認済みの削除 plan を適用した結果：`Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`
- state 用のバケットの削除：`delete-state-bucket.sh` が AWS CLI の `--query` の引数エラーで停止した。Terraform の state が空であることを再確認し、S3 API で state のバージョンと削除マーカーを計39件削除してから、バケット `simplechat-tfstate-<ACCOUNT_ID>-us-east-1` を削除した。S3 API でバケットが存在しないことを確認した。
- AWS API で、画面配信用 S3 バケット、CloudFront、Lambda、API Gateway、Cognito、CloudWatch Logs が削除済みであることを確認した。発展1で作成した Secrets Manager の `simplechat/gemini-api-key` も削除し、存在しないことを確認した。
