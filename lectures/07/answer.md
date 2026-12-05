# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：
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

```text

```

- STEP 4 の apply の最後の行：
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：
EOPIC5WA5W0LA
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
 -H 'Content-Type: application/json' \
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
2026-12-05T09:37:11.497000+00:00 2026/12/05/[$LATEST]3ffd3236620745afa3900f6f7fe04b8f Using model: us.amazon.nova-lite-v1:0
2026-12-05T09:37:13.197000+00:00 2026/12/05/[$LATEST]3ffd3236620745afa3900f6f7fe04b8f Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！いろいろなことができますよ。例えば：\n\n1. **情報提供**: 様々なトピックに関する質問に答えることができます。例えば、科学、技術、歴史、文化など。\n   \n2. **学習支援**: 数学、物理、化学、言語学習などの質問や問題を解説したり、練習問題を提供したりすることができます。\n\n3. **ライティングヘルプ**: エッセイ、レポート、メール、手紙など、さまざまな種類の文書を書く際に役立つヒントやサンプルを提供できます。\n\n4. **プログラミング**: プログラミング言語（Python、JavaScript、C++など）に関する質問や問題の解説、コードの修正などを提供できます。\n\n5. **アドバイス**: キャリア、健康、生活習慣、勉強方法など、日常生活で役立つアドバイスを提供できます。\n\n6. **クリエイティブなアイデア**: 物語のアイデア、レシピ、DIYプロジェクトなどのクリエイティブなアイデアを提供できます。\n\n具体的に何をしたいのか教えていただければ、より詳細なヘルプを提供できますよ！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 252, "totalTokens": 258, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}

```text

```

- 気づき・疑問：
デプロイの作業が増えたとはいえ、できることはこれまでのデプロイ前の実行結果と同じようなこと。また、AWSを用いて、比較的容易にデプロイができるのかなと思った。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
＜動作＞
時刻：UTC+0の時刻
モデル：us.amazon.nova-lite-v1:0
トークン："inputTokens": 6, "outputTokens": 252, "totalTokens": 258, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0
実行時間：3499.74 ms
＜公開範囲＞
terraform.tfvarsのallowed_emailsにあるアドレスのみサインアップとログインできる。ないものはサインアップもログインもできない。
＜構成＞
画面の配信→aws_cloudfront_distribution.website
画面ファイルの保存→aws_s3_bucket.website
利用者の認証→aws_cognito_user_pool.chatbot
APIの入口→aws_api_gateway_rest_api.chatbot、aws_api_gateway_stage.prod
アプリの処理→aws_lambda_function.chat
＜月額試算＞
6*0.36+252*3.01=760.68ドル
- AI ツールを使った箇所と、自分で確かめた範囲：
構成はAIツールを使って分類を行って調べた。それ以外はすべて自分でログなどを確かめた。
- 気づき・疑問：
あまり普段気にしないのでわからないが、出力トークンの値段が入力と比べてこんなに高かったかとすこし驚いた。生成モデルだからなのかなと思った。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id`を`us.amazon.nova-lite-v1:0`から`us.amazon.nova-micro-v1:0`に変更した。
- plan の差分（最後の行と、変わるリソース）：
Plan: 0 to add, 1 to change, 0 to destroy.

Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
- 変更の前後の結果（同じ質問での違い）：
なにができるかという質問に対して、変更後はできることの項目数が6項目から9項目に増え、多くの例を提示している。だが、変更後はそれぞれの項目で具体的にどういうことを提供してくれるのかの説明がない項目が多くを占めている。
入力トークン数は変わらなかったが、出力は"outputTokens": 299と増加した。
- 戻し方と、戻した結果：
モデルをmicroから元のliteに戻し、planとapplyを行った。結果、回答は変更前の同じモデルの回答とも変更後とも異なる回答を示した。入力トークン数は同じで出力は220と変更後に比べて減少したが、元の回答の場合と比べても減少したことがわかった。


## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
