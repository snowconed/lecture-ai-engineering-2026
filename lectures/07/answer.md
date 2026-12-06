# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：初回の `Plan:` の集計行は記録が残っておらず、件数を確認できなかった。
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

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

- STEP 4 の apply の最後の行：初回の `Apply complete!` の集計行は記録が残っておらず、件数を確認できなかった。
- STEP 4 の `cloudfront_distribution_id`：`EHFTBSFYJQONQ`
- STEP 5 のログイン前の API の結果（`curl` の1行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ：

```text
2026-12-06T08:35:28.398000+00:00 2026/12/06/[$LATEST]c562e78267e744b7b8dce60cdd1de8fe Using model: us.amazon.nova-lite-v1:0
2026-12-06T08:35:29.243000+00:00 2026/12/06/[$LATEST]c562e78267e744b7b8dce60cdd1de8fe Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問があれば、遠慮なく聞いてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 26, "totalTokens": 29, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T08:35:29.259000+00:00 2026/12/06/[$LATEST]c562e78267e744b7b8dce60cdd1de8fe REPORT RequestId: 0ca269a4-e0c1-4278-a351-739ae2bbecde    Duration: 2787.89 ms    Billed Duration: 3133 ms    Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 344.98 ms
```

- 気づき・疑問：ログイン前のAPIは401を返し、ログイン後に画面から送った質問には回答が返った。ログを探すときは、質問を送った時刻が検索範囲に入っているかを確かめる必要があると分かった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：チャットの動作と構成を確認し、ログのトークン数から月額の推論料金を試算した。実装では出力上限を変更し、同じ質問で回答を比べてから設定を元に戻した。
- 基礎の記録：
  - 動作：12月6日17:35（日本時間）、Amazon Nova Liteが日本語で応答した。入力は3トークン、出力は26トークンで、Lambdaの実行時間は2,787.89 msだった。
  - 公開範囲：ログイン画面は誰でも開ける。チャットを使えるのは招待を受けてログインした利用者だけで、画面からの新規登録はできない。
  - 構成：S3に保存した画面をCloudFrontで配信する。Cognitoで認証し、API Gatewayを経由してLambdaがBedrockを呼び出す。実行ログはCloudWatch Logsに保存する。
  - 月額試算：100人が1日10回、月20日使うと月20,000回になる。毎回が入力3・出力26トークンで、100万トークンあたり入力0.06ドル、出力0.24ドルとすると、推論料金は `20,000 × (3 × 0.06 + 26 × 0.24) ÷ 1,000,000 = 0.1284` ドル（約0.13ドル）。無料枠適用前のBedrock推論料金で、Lambdaなどの利用料は別途かかる。[Amazon Bedrockの料金](https://aws.amazon.com/bedrock/pricing/)
- AIツールを使った箇所と、自分で確かめた範囲：Codexにはログの調べ方、料金の試算、設定の変更手順、解答の整理を手伝ってもらった。コマンドは自分でCodespacesで実行し、チャット画面の回答、Lambdaのログ、Terraformの変更計画と復元結果を確認した。
- 気づき・疑問：回答が途中で切れたとき、ログの `stopReason` を見ると、モデルが回答を終えたのか、出力上限に達したのかを区別できた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：出力上限を下げると回答がどこで終わるかを確かめるため、`simplechat/lambda/index.py` の `maxTokens` を512から16に変更した。

- plan の差分（最後の行と、変わるリソース）：`aws_lambda_function.chat` の `source_code_hash` が変わり、既存のLambda関数1件が更新対象になった。planの最後の行は `Plan: 0 to add, 1 to change, 0 to destroy.`

- 変更の前後の結果（同じ質問での違い）：「AWS Lambdaの特徴を3つ、それぞれ1文で説明してください」と質問した。入力はどちらも15トークンだった。変更前は144トークンで3つの特徴を説明し、終了理由は `end_turn` だった。変更後は16トークンの上限に達し、1つ目の説明が「AWS Lambda」で途切れた。終了理由も `max_tokens` に変わった。

- 戻し方と、戻した結果：`maxTokens` を16から512に戻した。復元後の `terraform plan` に `No changes. Your infrastructure matches the configuration.` と表示され、AWS上の構成と設定が一致することを確認した。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：
済

- `terraform destroy` の最後の行：
Destroy complete! Resources: 36 destroyed.

- state用バケットの削除結果：
バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
