# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Releasing state lock. This may take a few moments...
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
      + source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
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

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-df7c679398ee5041e75c963ae1"
- STEP 4 の `cloudfront_distribution_id`："EXRSCIR4X5UL7"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/1.1 401 Unauthorized
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-02T05:11:27.003000+00:00 2026/12/02/[$LATEST]5c1fd1beb89f4c5ca5b33fb33e885435 Using model: us.amazon.nova-lite-v1:0
2026-12-02T05:11:28.392000+00:00 2026/12/02/[$LATEST]5c1fd1beb89f4c5ca5b33fb33e885435 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムの天気情報は提供できません。しかし、天気予報をチェックする方法はいくつかあります：\n\n1. **ウェブブラウザ**: 天気予報サイト（例：Yahoo!天気、ウェザーニュースなど）にアクセス。\n2. **スマートフォン**: 天気アプリを開く。\n3. **音声アシスタント**: GoogleアシスタントやAmazon Alexaなどを使って、「明日の天気はどうですか？」と尋ねてみてください。\n\nこれらの方法で明日の天気を確認してみてください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 45, "outputTokens": 122, "totalTokens": 167, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T05:11:28.404000+00:00 2026/12/02/[$LATEST]5c1fd1beb89f4c5ca5b33fb33e885435 REPORT RequestId: f2a0ded1-32d5-48b7-b110-3928d5f51067    Duration: 1405.60 ms   Billed Duration: 1406 ms        Memory Size: 128 MB     Max Memory Used: 90 MB

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展1
- やったこと：AWSを利用したアプリケーションのデプロイを実行した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：
    - 時刻：2026-12-02T05:11:27
    - 使ったモデル：us.amazon.nova-lite-v1:0
    - トークン数：入力45、出力122、合計167
    - 実行時間：1405.60 ms
  - 公開範囲：公開時に自身のアカウント（メールアドレス）宛てにサインアップの案内があり、登録後、自身のアカウントでログインした際にチャットが利用できるようになった。ログインの工程を飛ばして直接APIを叩いても401エラーとなった。
  - 構成：
    - 画面の配信：aws_cloudfront_distribution.website
    - 画面ファイルの保存：aws_s3_bucket.website、aws_s3_object.index_html、aws_s3_object.config_js、aws_s3_object.frontend[...]
    - 利用者の認証：aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot、aws_cognito_user.allowed[0]
    - API の入口：aws_api_gateway_rest_api.chatbot、aws_api_gateway_resource.chat、aws_api_gateway_method.chat_post、aws_api_gateway_integration.chat_post、aws_api_gateway_authorizer.cognito、aws_api_gateway_deployment.chatbot、aws_api_gateway_stage.prod
    - アプリの処理：aws_lambda_function.chat、aws_lambda_permission.api_gateway、aws_iam_role.chat_lambda、aws_iam_role_policy.chat_lambda_bedrock、aws_iam_role_policy_attachment.chat_lambda_basic
    - 回答の生成：aws_iam_role_policy.chat_lambda_bedrock（Bedrock 呼び出し権限）
    - ログ：aws_cloudwatch_log_group.chat_lambda
  - 月額試算：
    - 仮定：ユーザー1名（自身）、問い合わせ回数40回／日、30日／月
    - １回あたりトークン数：入力45、出力122
    - 利用料金：Amazon Nova 2 Lite（us-east-1）、Price per 1M-input/USD0.30、Price per 1M-output/USD2.50
    - 試算：(1名 × 40回／日 * 30日／月) * (45input-tokens × USD0.30 ÷ 1M + 122output-tokens × USD2.50 ÷ 1M) = USD0.3822／月
- AI ツールを使った箇所と、自分で確かめた範囲：画面構成のパーツの対応関係はAIを利用し内容確認。それ以外は自身で確認。
- 気づき・疑問：単純に月に約0.4ドル／1名と考えると、うっかり公開してしまった際のリスクとして許容できる人数や期間も検討できる（何日以内に検知等）と感じた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：simplechat/lambda/index.py の maxTokensを512→1024へ変更。生成内容が途中で途切れてしまったため
- plan の差分（最後の行と、変わるリソース）：
  - 最後の行：Releasing state lock. This may take a few moments...
  - 変わるリソース：aws_lambda_function.chatのsource_code_hash "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8=" -> "9QbdXPjtyYweqytuZJNYi1alT5PJmYmMgzYFyGB/Hd8="
- 変更の前後の結果（同じ質問での違い）：質問「無病息災を貴ぶ生活とはどのようなもの？」
  - 変更前：outputTokens512で途切れた。{"text": "「無病息災を貴ぶ生活」とは、健康 で平和な日々を大切にし、病気や災害から身を守ることを優先する生活様式を指します。この考え方は、特に東アジアの文化圏で見られる健康志向や安全志向の価値観に基づいています。以下にその特徴 をいくつか挙げます。\n\n### 1. **健康志向**\n- **バランスの取れた食事**：新鮮な野菜や果物、タンパク質、全粒穀物など栄養バランスの良い食事を心がける。\n- **適度な運動**：毎日の適度な運動や散歩を取り入れ、身体を動かす習慣を持つ。\n- **睡眠の質の向上**：十分な睡眠時間を確保し、質の良い睡眠をとることで体力を維持する。\n\n### 2. **予防重視**\n- **定期的な健康診断**：定期的な健康診断を受け、早期発見と早期治療を目指す。\n- **予防接種**：ワクチン接種を積極的に受け、感染症から身を守る。\n- **健康的な生活習慣**：禁煙、適度な飲酒、ストレス管理など、生活 習慣を整える。\n\n### 3. **環境への配慮**\n- **清潔な生活環境**：家の中や周囲の環境を清潔に保ち、衛生面に気を配る。\n- **自然との共生**：自然を尊重し、環境に優しい生活を送ることで健康的な環境を維持する。\n\n### 4. **精神的な安寧**\n- **ストレス管理**：ヨガ、瞑想、禅などの精神的リラクゼーション法を取り入れ、心の平和を保つ。\n- **社会との調和**：良好な人間関係を築き、社会との調和を図ることで精神的な安寧を得る。\n\n### 5. **災害への備え**\n- **防災グッズの準備**：地震や台風など自然災害に備えて、必要な防災グッズを常備する。\n- **避難経路の把"}
  - 変更後：outputTokens697で全文生成に成功。{"text": "「無病息災を貴ぶ生活」とは、健康 で平穏な日々を送ることを重視する生活様式を指します。この概念は、特に東アジアの文化、特に中国や日本で、長寿や健康的な生活に結びつける価値観として強く意識されています。以下に、その具体 的な特徴を挙げます。\n\n### 1. **健康的な食生活**\n   - **バランスの取れた食事**：栄養バランスの良い食事を心がけます。野菜、果物、魚、豆類、全粒穀物など、多様な食材を取り入れることで 、体に必要な栄養素を確保します。\n   - **適量の食事**：過食を避け、適量の食事を心がけます。東洋医学では、過剰な食事は体に負担をかけ、病気の元となるとされています。\n\n### 2. **規則正 しい生活リズム**\n   - **適度な睡眠**：十分な睡眠をとることで、体を休め、免疫力を高めます。不規則な睡眠は体に悪影響を与えるため、夜更かしを避け、決まった時間に寝るよう心がけます。\n   - **適度な運動**：毎日適度な運動をすることで、体を活性化させます。散歩、ヨガ、太極拳などのゆったりとした運動が推奨されます。\n\n### 3. **ストレス管理**\n   - **瞑想や呼吸法**：ストレスを軽減するために、瞑想や深呼吸などのリラクゼーション技術を取り入れます。\n   - **自然との触れ合い**：自然の中で時間を過ごすことで、心を落ち着かせ、精神的な安定を得ます。\n\n### 4. **予防医学**\n   - **定期的な健康診断**：定期的に健康診断を受け、早期発見と早期治療を目指します。\n   - **予防接種**：予防接種を適切に受け、感染症から身を守ります。\n\n### 5. **精神的 な豊かさ**\n   - **感謝の気持ち**：日々の生活の中で、小さな幸せや感謝の気持ちを大切にします。\n   - **人間関係の構築**：良好な人間関係を築き、社会的なサポートネットワークを持つことで 、精神的な安定を得ます。\n\n### 6. **環境の整備**\n   - **清潔な生活環境**：住む環境を清潔に保ち、害虫や細菌の侵入を防ぎます。\n   - **適度な換気**：室内の空気を常に清浄に保ち、新鮮な空気を呼吸します。\n\nこれらの要素をバランス良く取り入れることで、「無病息災」という理想的な生活を追求することができます。健康だけでなく、精神的な豊かさや社会的なつながりも大切にする ことで、より充実した生活を送ることができるでしょう。"}
- 戻し方と、戻した結果：simplechat/lambda/index.py の maxTokensを1024→512へ変更し、terraform plan→applyの順に実行。
  - 変わるリソース：aws_lambda_function.chatのsource_code_hash "9QbdXPjtyYweqytuZJNYi1alT5PJmYmMgzYFyGB/Hd8=" -> "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
  - 戻した結果：outputTokens512で途切れる状態に戻った。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
  - 接続先：Gemini API（https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent）
  - モデル：gemini-3.5-flash-lite
- API の仕様（認証・リクエストとレスポンスの形）：
  - 認証：HTTPS（POST）でリクエストヘッダーにx-goog-api-key（API キー）とContent-Type: application/jsonを付与して送信
  - リクエスト：会話履歴（user/modelのparts[].text）を並べたcontentsと、generationConfig（maxOutputTokens、temperature、topPなど）を JSONで送信
  - レスポンス：JSONのcandidates[0].content.parts[0].textにアシスタントの応答テキストが返る
- API キーの渡し方：CLIからあらかじめAWS Secrets ManagerにAPIキーを登録し、lambda.tfでシークレット名（GEMINI_API_KEY_SECRET_NAME）を環境変数としてLambdaに渡しつつIAMロールにsecretsmanager:GetSecretValueを付与。index.py側では環境変数からシークレット名を読んでboto3のsecretsmanagerから取得し、グローバル変数（_cached_api_key）にキャッシュして毎回APIを呼ばないようにした。
- 観測した失敗と、その原因・修正の根拠：結果としてデプロイ後の失敗は特になかったが、接続方法の変更と対応するスクリプトの記述確認、初見となるterraformの設計書の変更、AWS Secrets Managerの利用方法等、多くの躓きポイントがあり、ドキュメントや生成AIを頼りながら進めることとなった。
- 動作の結果（Lambda のログなど）：apply後にチャット画面からメッセージを送信し、Lambdaが正常実行された。CloudWatch Logs（/aws/lambda/simplechat-chat）でUsing model:、Calling Gemini API with payload:、Gemini response:、および REPORTが出力され、画面側にも Gemini の応答が返ることを確認した。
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
- `terraform destroy` の最後の行：Destroy complete! Resources: 37 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-999999999999-us-east-1 を削除しました。
