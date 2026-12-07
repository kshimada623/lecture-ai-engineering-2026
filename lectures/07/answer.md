# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
  - Plan: 36 to add, 0 to change, 0 to destroy.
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
  - Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：
  - E29JY83UP2YHAI%
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
  - HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T06:53:07.176000+00:00 2026/12/05/[$LATEST]ab0ef3bfde784057b040fd99f575ac89 Using model: us.amazon.nova-lite-v1:0
2026-12-05T06:53:09.808000+00:00 2026/12/05/[$LATEST]ab0ef3bfde784057b040fd99f575ac89 Bedrock response: {"output": {"message": {"content": [{"text": "生成AI（Generative AI）のメリットとデメリットをそれぞれ3つずつ以下に示します。\n\n### メリット\n\n1. **創造性の拡大**\n   - 生成AIは芸術、音楽、文学などの分野で新しい作品を生み出すことができます。アーティストや作家がアイデアを生み出す際のツールとして活用できるため、創造性の幅を広げることができます。\n\n2. **効率性の向上**\n   - データの生成や処理、パターンの識別など、多くのタスクにおいて生成AIは人間の作業を補助し、効率を高めることができます。例えば、デザイン業務やコンテンツ生成においては、迅速に多数のアイデアを生み出すことができます。\n\n3. **カスタマイズと自動化**\n   - 生成AIは特定のニーズや要件に基づいてカスタマイズされたコンテンツや製品を生成できます。自動化されたプロセスにより、手作業で行うよりも速く、より一貫した品質の高い結果を提供することができます。\n\n### デメリット\n\n1. **品質と一貫性の課題**\n   - 生成AIによって生成されたコンテンツや製品は、必ずしも人間の基準や期待に適合するとは限りません。品質や一貫性が不十分な場合があり、特に複雑なタスクや専門的な分野では問題が顕著になる可能性があります。\n\n2. **倫理的・法的問題**\n   - 生成AIによって生成されたコンテンツが著作権、プライバシー、不正使用などの問題を引き起こす可能性があります。例えば、著名人の肖像や音声を合成して不正に使用したり、フェイクニュースを生成したりするケースが懸念されます。\n\n3. **依存とスキル低下**\n   - 生成AIの利用が増えると、人間の創造性やスキルが低下する可能性があります。生成AIに頼りすぎることで、独自のアイデアを生み出す能力や専門知識の習得が十分に行われなくなる可能性があります。"}], "role":"assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 17, "outputTokens": 470, "totalTokens": 487, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T06:53:09.818000+00:00 2026/12/05/[$LATEST]ab0ef3bfde784057b040fd99f575ac89 REPORT RequestId: a537e8ce-3067-4c12-bb7e-8b3e4086fedf       Duration: 4454.14 ms       Billed Duration: 4798 ms        Memory Size: 128 MB     Max Memory Used: 90 MB     Init Duration: 343.28 ms
```

- 気づき・疑問：
  - クラウドの知識が少なくても，Terraformを用いることで簡単にクラウド上にアプリケーションを展開できることに驚いた．
  - インターネット上で第三者がどこまでアクセスできるのか，利用者数が増加した場合にどの程度の運用費用が発生するのかが気になった．

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  - 公開範囲：チャット画面はURLを知っていれば閲覧できるが，チャット機能を利用できるのは事前に登録されたユーザーのみである．未認証のAPIアクセスでは401エラーが返り，利用者が自由にアカウントを作成することもできない．
  - 構成：

    - 画面の配信：aws_cloudfront_distribution.website
    - 画面の保存：aws_s3_bucket.website
    - 利用者の認証：aws_cognito_user_pool.chatbot
    - APIの入口：aws_api_gateway_rest_api.chatbot
    - アプリの処理：aws_lambda_function.chat
    - 回答の生成：Amazon Bedrock（Nova Lite）
    - ログの保存：aws_cloudwatch_log_group.chat_lambda
  - 動作：

    - 実行日時：2026/12/05 16:04（JST）
    - 使用モデル：us.amazon.nova-lite-v1:0
    - 入力トークン数：508
    - 出力トークン数：470
    - 実行時間：4276.07 ms
  - 正常に回答が生成されることを確認した．
  - 月額試算：

    - 利用者数：100人
    - 1人あたりの質問数：1日10回
    - 月間利用日数：20日
    - 月間質問数：20000回
    - 入力単価：0.06 USD/100万トークン
    - 出力単価：0.24 USD/100万トークン
    - 月額費用：20000 × (508 × 0.06 + 470 × 0.24) / 1000000
      = 約2.87 USD（約459円）
    - 無料利用枠適用前の推論費用であり、その他のAWSサービスの費用は含まない．

    参照：https://aws.amazon.com/bedrock/pricing/
- AI ツールを使った箇所と、自分で確かめた範囲：

  - ChatGPTを用いて作業手順の確認，記録の整理，費用の試算を行った．
  - コマンドの実行とアプリの動作確認は自分で行った．
- 気づき・疑問：

  - 簡単なチャットツールを学校の1教室程度の規模で利用する場合，月額の推論費用は想定よりも安いと感じた．
  - 一方で，数万人が利用するサービスでは，利用者数に比例して推論費用が増加すると考えられるため，大規模な運用では費用を抑える工夫が重要になると感じた．

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：

  - terraform.tfvarsのmodel_idをAmazon Nova LiteからAmazon Nova Microに変更.
  - モデルの違いによる回答内容や処理時間，トークン数の変化を比較するため．
- plan の差分（最後の行と、変わるリソース）：

  - Plan: 0 to add, 1 to change, 0 to destroy.
  - 変わるリソース：aws_lambda_function.chat
- 変更の前後の結果（同じ質問での違い）：

  * Nova Lite：出力420トークン，実行時間4390.29 ms
  * Nova Micro：出力402トークン，実行時間3678.72 ms
    * どちらも質問の要求を満たしており，回答内容に違いは感じられなかった．
- 戻し方と、戻した結果：

  - terraform.tfvarsのmodel_idをNova Liteに戻し，terraform planで変更内容を確認した後，terraform applyを実行した．正常に回答が返ることと，ログ上で使用モデルがNova Liteに戻ったことを確認した．

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：

  - 接続先：Google Gemini API
  - 使用モデル：gemini-3.5-flash-lite
- API の仕様（認証・リクエストとレスポンスの形）：

  - 認証：x-goog-api-keyヘッダーによるAPIキー認証
  - リクエスト：contents内のpartsに質問を格納
  - レスポンス：candidates[0].content.parts[0].textから回答を取得
- API キーの渡し方：

  - APIキーをAWS CLIでSecrets Managerに保存し，Lambdaの環境変数にはシークレットのARNのみを渡した．
  - また，IAMロールに対象のシークレットを読み取る権限を付与し，APIキーがコードやTerraformのstateに直接保存されない構成とした．
- 観測した失敗と、その原因・修正の根拠：

  - とくになし
- 動作の結果（Lambda のログなど）：

  - 使用モデル：gemini-3.5-flash-lite
  - 入力トークン数：14
  - 出力トークン数：449
  - 合計トークン数：463
  - 実行時間：6413.51 ms
  - 最大メモリ使用量：92 MB
  - Gemini APIから正常に回答が返ることを確認した．
  - Novaと比較すると，具体例に加えて利用時の注意点をまとめた回答が得られた．一方，今回の測定では実行時間が長くなった．
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

  - PythonコードとTerraformの設定を元に戻し，モデルIDをNova Liteに変更した．再デプロイ後，正常に回答が生成されることを確認した．
  - Plan: 0 to add, 1 to change, 1 to destroy.
    Using model: us.amazon.nova-lite-v1:0

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：

  - エラーが発生せず，平均応答時間がBlue以下であり，回答品質を維持しながら推論費用を削減できる場合に切り替える．基準を満たさない場合は切り戻す．
    - Greenの呼び出し回数が3件未満の場合は，追加で30回呼び出す．応答時間の比較からはコールドスタートを除外する．
  - エラーが0件であり，平均実行時間がBlue以下で，回答品質を維持しながら推論費用を削減できること．Greenの実行回数が3件未満の場合は30回の呼び出しを追加する．なお，平均実行時間の比較からはコールドスタートを除外する．
- 2-1 Green の変更：

  - 使用するLLMをNova LiteからNova Microに変更し，推論費用の削減と応答時間の短縮を図る．
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：

  - エイリアス化：Plan: 3 to add, 3 to change, 2 to destroy.
  - カナリア：Plan: 0 to add, 2 to change, 0 to destroy.
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：

  - 10.273秒．切り戻し後は30回すべてでVersion 1が実行された．
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：

  - AWS CLIによるエイリアスの直接変更は1.596秒で完了した．その後，Terraformのplanで `<span>function_version = "2" -> "1"</span>` という差分が検出された．今回は検証目的の変更であるため，Terraformの設定にAWSの状態を合わせた．apply後にplanを実行し，差分がないことを確認した．緊急時にはAWS CLIによる直接変更が有効であるが，構成の再現性や管理の一貫性を維持するため，Terraformの設定と実際の状態を一致させる必要があると考えた．
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
  - 済
- `terraform destroy` の最後の行：
  - Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
  - 削除スクリプトでAWS CLIのクエリ解析エラーが発生したため，Pythonで削除対象のJSONを作成した．AWS CLIで33件のバージョンおよび削除マーカーを削除し，state用のS3バケットを削除した．
  - Secrets Managerに保存したGemini APIキーについても，AWS CLIを用いて削除した．
