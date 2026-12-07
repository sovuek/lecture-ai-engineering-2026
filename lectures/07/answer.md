# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- 作業した場所：Codespaces ではなく、自分の Windows PC（Git Bash）。Terraform 1.17.2（Codespaces と同じ版）・AWS CLI 2.43.3・Node.js 26 を入れて、problem.md と同じコマンドを実行した。AWS へのログインは `aws configure sso --use-device-code` と同じ値（セッション名 `aie-sso`、プロファイル名 `lecture-practical-ai-engineering`）を設定ファイルに書き、`aws sso login --use-device-code` でログインした
- STEP 1 の確認：`Arn` に `AWSReservedSSO_Student_` が含まれることを確かめた（Arn そのものは貼らない）。Bedrock の確認コマンドでは `Hello! How can I assist you today? …` と返り、自分のアカウントの Bedrock を使えた（共有の Bedrock への切り替えは起きていない）
- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
  - 作成（add）だけで、削除・置き換えはなかった。`aws_cloudfront_distribution.website`・`aws_cognito_user_pool.chatbot`・`aws_cognito_user.allowed[0]`・`aws_lambda_function.chat` などが作られる
  - `aws_iam_role_policy.chat_lambda_bedrock` で Lambda に許可される操作は `bedrock:InvokeModel` と `bedrock:InvokeModelWithResponseStream`、それと共有の Bedrock のロールを引き受ける `sts:AssumeRole` だけだった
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`（CloudFront の作成に 2 分 58 秒かかった）
- STEP 4 の `cloudfront_distribution_id`：`E3JDGP93VHZ9CA`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/1.1 401 Unauthorized`（本文は `{"message":"Unauthorized"}`、`x-amzn-ErrorType: UnauthorizedException`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T02:43:08.807000+00:00 2026/12/07/[$LATEST]eb93e8ba4ae0476486df298c48061ee8 Using model: us.amazon.nova-lite-v1:0
2026-12-07T02:43:09.694000+00:00 2026/12/07/[$LATEST]eb93e8ba4ae0476486df298c48061ee8 Bedrock response: {"output": {"message": {"content": [{"text": "はじめまして！私はAIアシスタントです。どんなことでお手伝いができるでしょうか？何か質問や話したいことがあれば、どうぞお気軽にどうぞ！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 41, "totalTokens": 45, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T02:43:09.708000+00:00 2026/12/07/[$LATEST]eb93e8ba4ae0476486df298c48061ee8 REPORT RequestId: 77588052-4dfe-433b-a646-b0fd4314e4b4	Duration: 2728.22 ms	Billed Duration: 3147 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 418.13 ms
2026-12-07T02:43:27.452000+00:00 2026/12/07/[$LATEST]eb93e8ba4ae0476486df298c48061ee8 Using model: us.amazon.nova-lite-v1:0
2026-12-07T02:43:29.659000+00:00 2026/12/07/[$LATEST]eb93e8ba4ae0476486df298c48061ee8 Bedrock response: {"output": {"message": {"content": [{"text": "もちろんです！私はオープンソースの言語モデルに基づいたAIアシスタントで、幅広い知識と情報を活用してあなたの質問に答えることができます。以下に、私についての主な特徴をいくつか紹介します：\n\n1. **知識の幅広さ**：多岐にわたるトピックについて情報を提供できます。科学、技術、歴史、文化、芸術、エンターテイメントなど、ほぼあらゆる分野にわたる質問に対応できます。\n\n2. **即時性**：最新の情報は提供できませんが、多くのトピックに関する広範な知識を持っています。それでも、一般的な情報やトレンドについては最新の情報をお届けできるよう努めています。\n\n3. **多言語対応**：日本語をはじめ、英語やその他多くの言語での会話が可能です。\n\n4. **学習能力**：継続的に学習し、新しい情報を吸収する能力があります。ただし、特定の個人や企業のデータに基づく情報は提供できません。\n\n5. **機密情報の取り扱い**：個人情報や機密情報を共有することはできません。プライバシーとセキュリティに細心の注意を払っています。\n\n6. **非偏見的**：中立的な立場で情報を提供し、個人や特定のグループに対する偏見を持ちません。\n\nあなたがどんな質問やトピックについて話したいか、ぜひ教えてください！お手伝いできることを喜びに思っています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 56, "outputTokens": 316, "totalTokens": 372, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T02:43:29.661000+00:00 2026/12/07/[$LATEST]eb93e8ba4ae0476486df298c48061ee8 REPORT RequestId: f17dfc2b-2a33-4ae0-92a4-c3896157c3b4	Duration: 2208.57 ms	Billed Duration: 2209 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
```

- 気づき・疑問（Claude が結果から整理したもの。自分の感想は「宿題」の欄に書いた）：
  - 2 回目の質問の入力トークンは 56 で、1 回目（4）より大きい。ログの payload を見ると、1 回目の質問と回答も一緒に送っていた。会話を続けるほど、1 回あたりの入力（＝費用）が増える
  - ログインせずに API を呼ぶと 401 になり、そのとき Lambda のログには何も出なかった。API Gateway が Cognito のトークンを確かめて入口で止めるので、ログインしていない人のアクセスでは Lambda も Bedrock も動かず、料金もかからない
  - 1 回目だけ `REPORT` の行に `Init Duration: 418.13 ms` があった（コールドスタート）。2 回目は同じ実行環境を使い回したので、起動の時間がない
  - 「きみについておしえて」に、Nova Lite は「オープンソースの言語モデルに基づいた AI アシスタント」と答えた。Amazon Nova はオープンソースのモデルではないので、モデルが自分について言うことは、そのまま信じられない
  - 最初、アプリの画面にログインできなかった。原因は、Password の欄に仮パスワードではなく別の文字（`1`）を入れていたこと。仮パスワードを送り直して（problem.md の「うまくいかないとき」の `admin-create-user --message-action RESEND`）、メールの仮パスワードを貼り付けたらログインできた。`Incorrect username or password.` は、アドレス違いでもパスワード違いでも同じ表示になる

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：**基礎**
- やったこと：演習の STEP 1〜5 を終え（初回デプロイ、ログイン、質問と回答、ログイン前の 401、Lambda のログ）、基礎の 4 つ（動作・公開範囲・構成・月額試算）を記録した。提出の前に、手順書の「片付け」も行った（下の「片付け」）
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

**動作**（STEP 5 の Lambda のログで確かめたこと。時刻は日本時間。ログの時刻は UTC なので +9 時間）

| 時刻 | 質問 | 使ったモデル | 入力トークン | 出力トークン | 実行時間（Duration） | 課金される時間 | メモリ使用量 |
|---|---|---|---|---|---|---|---|
| 2026-12-07 11:43:06 | はじめまして | `us.amazon.nova-lite-v1:0` | 4 | 41 | 2728.22 ms（起動 418.13 ms を含む） | 3147 ms | 90 MB / 128 MB |
| 2026-12-07 11:43:27 | きみについておしえて（2 回目） | `us.amazon.nova-lite-v1:0` | 56 | 316 | 2208.57 ms | 2209 ms | 90 MB / 128 MB |

- 2 回とも `stopReason` は `end_turn`（最後まで生成して終わった。`maxTokens` 512 で途中で切れてはいない）
- `Switching to the shared Bedrock role` の行はなく、自分のアカウントの Bedrock で動いた

**公開範囲**

| 入口 | 誰が使えるか | 確かめたこと |
|---|---|---|
| 画面の URL（CloudFront） | URL を知っていれば誰でも開ける。ただし表示されるのはログイン画面だけ | ログインせずに開いて HTTP 200。画面ファイルを置いた S3 に直接アクセスすると HTTP 403（S3 は一般公開をすべて禁止していて、CloudFront からだけ読める） |
| API（API Gateway の `/chat`） | ログインした利用者だけ（Cognito のトークンが必要） | トークンなしの `curl` で `401 Unauthorized`。Lambda は呼ばれず、ログにも出ない |
| サインアップ | 誰もできない。ログインできるのは `allowed_emails` に書いた 1 つのアドレスだけ | 画面に **Create Account** のタブがない。ユーザープールが「管理者だけがユーザーを作れる」設定（`AllowAdminCreateUserOnly = true`）になっている |

- ログインしないとできないこと：質問を送って回答をもらうこと（API の呼び出し）。つまり、Bedrock（料金がかかる部分）は、ログインした人しか使えない
- 画面の URL は人に教えていない（ここにも書いていない）

**構成**（`terraform state list` で表示した 36 個のリソースを、「演習で作るアプリ」の表の役割に当てはめた。`data.` で始まる読み取り専用の 8 行は除く）

| 役割 | AWS のサービス | リソース（`terraform state list` の名前） |
|---|---|---|
| 画面の配信（CDN） | Amazon CloudFront | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`（CloudFront だけが S3 を読めるようにする） |
| 画面ファイルの保存 | Amazon S3 | `aws_s3_bucket.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend["assets/index-CcxwEGk7.css"]`、`aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]` |
| 利用者の認証 | Amazon Cognito | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`（`allowed_emails` のユーザー） |
| API の入口 | Amazon API Gateway | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_authorizer.cognito`（トークンを確かめる）、`aws_api_gateway_integration.chat_post`（Lambda につなぐ）、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、CORS 用の `aws_api_gateway_method.options[*]`・`aws_api_gateway_method_response.options[*]`・`aws_api_gateway_integration.options[*]`・`aws_api_gateway_integration_response.options[*]`・`aws_api_gateway_gateway_response.cors[*]` |
| アプリの処理 | AWS Lambda | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`（API Gateway から呼んでよい許可）、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
| 回答の生成 | Amazon Bedrock | Bedrock 自体は Terraform で作らない。呼び出す権限の `aws_iam_role_policy.chat_lambda_bedrock` と、`aws_lambda_function.chat` の環境変数 `MODEL_ID` が対応する |
| ログ | Amazon CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda`（保持期間 7 日） |

**月額試算**

前提：

1. 1 か月の質問数：problem.md の例と同じ、利用者 100 人 × 1 日 10 回 × 20 日 = **20,000 回**
2. 1 回あたりのトークン数：STEP 5 のログの `usage` の 2 回の平均。入力 (4 + 56) ÷ 2 = **30**、出力 (41 + 316) ÷ 2 = **178.5**
3. 単価（`terraform output model_id` = `us.amazon.nova-lite-v1:0`、米国東部・オンデマンド・Standard）：入力 **$0.06**、出力 **$0.24**（100 万トークンあたり）。AWS の料金 API（`aws pricing get-products --service-code AmazonBedrock`、2026-12-01 から有効な価格）で `USE1-NovaLite-input-tokens` = $0.00006／1,000 トークン、`USE1-NovaLite-output-tokens` = $0.00024／1,000 トークンを確かめた。講義資料 p.95・p.97 の値とも同じ（`us.` で始まるモデル ID は、米国内のクロスリージョン推論を使う）

推論の月額：

- 入力：20,000 回 × 30 トークン = 600,000 トークン = 0.6M × $0.06 = **$0.036**
- 出力：20,000 回 × 178.5 トークン = 3,570,000 トークン = 3.57M × $0.24 = **$0.857**
- 推論の合計：**約 $0.89／月**（出力が 96% を占める。Nova Lite は出力の単価が入力の 4 倍で、回答も質問より長いため）

ほかのサービス（無料利用枠を引く前。料金 API で単価を確かめた、米国東部）：

| サービス | 計算 | 月額 |
|---|---|---|
| Lambda（実行時間） | 20,000 回 × 平均 2.678 秒（ログの課金時間 3147 ms と 2209 ms の平均）× 0.125 GB = 6,695 GB 秒 × $0.0000166667 | $0.112 |
| Lambda（リクエスト） | 20,000 回 × $0.20／100 万回 | $0.004 |
| API Gateway（REST API） | 20,000 回 × $3.50／100 万回 | $0.070 |
| CloudFront・S3・CloudWatch Logs | 画面ファイル（約 1.1 MB、圧縮後 約 0.25 MB）の配信と、ログの保存。利用者の数・画面を開く回数・キャッシュの効き方で変わるので、今回は計算していない | （未計算） |

- 合計（計算したもの）：$0.89 ＋ $0.112 ＋ $0.004 ＋ $0.070 ≒ **約 $1.08／月**
- 講義資料 p.95 の仮定（1 回あたり入力 2,000・出力 500 トークン）で計算すると、推論だけで 40 × 0.06 ＋ 10 × 0.24 = **$4.80／月**。今回の実測は短い質問 2 回なので、会話が長くなったり、長い回答を求めたりすると、この値に近づく（会話を続けると、それまでの会話も毎回入力に入るため）
- 無料利用枠の条件（Lambda・API Gateway・CloudFront など）は、このアカウントで使えるかどうかも含めて、別に確かめる必要がある

- AI ツールを使った箇所と、自分で確かめた範囲：下の「AI ツールの使い方」に書きました
- 自分の気づき（感想）：
  - AIに手伝ってもらいながらですが、自分のチャットアプリがクラウド上で実際に動き、ログインして質問したら返事が返ってきたときは興奮しました。講義の「手元で動くだけでなく、利用者が使える形で届けて初めて価値になる」という話を、実際に体験できたと思います。また、月額を試算してみると、今回の使い方なら月1ドルほどでしたが、講義では上位のモデルに変えるだけで料金が約88倍になる例もありました。アプリは公開して終わりではなく、使える人を絞ることや、費用を見積もること、使わなくなったら片付けることまで含めて運用するのが、仕事でアプリを扱ううえで大事なんだと感じました。
  - （「動いて興奮した」「試算・見積もりや運用が仕事で大事だと思った」は自分の感想。それを、Claude が講義の内容（p.5 の届け方、p.95・p.98 の費用の試算、p.66 の公開範囲、p.117 の片付け）と結び付けて文章に整えた）
- 気づき・疑問（Claude が結果から整理したもの）：
  - 月額の大部分は推論（Bedrock）で、Lambda や API Gateway は小さい。費用を抑えるには、回答の長さ（`maxTokens`）や、送る会話の履歴の長さを見直すのが効きそう
  - 公開範囲は「画面は誰でも開ける、API はログインした人だけ、サインアップは誰もできない」の 3 段になっていた。URL を知られても、ログインできなければ料金のかかる部分は使えない。講義 p.66 の「URL を知っていることだけで利用を許可しない」がこの形になっていた
  - 疑問：画面ファイルは CloudFront からしか読めないのに、画面の URL 自体は誰でも開ける。社内向けなどで画面も隠したいときは、WAF（講義 p.67）で IP アドレスを絞るなどが必要になるのか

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

## AI ツールの使い方

- **Claude（Claude Code）がやったこと**：第7回の講義・演習資料、第6回の宿題解説、AWS アクセスポータルの手順書と problem.md を読んで手順を整理した。自分の PC に Terraform・AWS CLI・Node.js を入れ、lec07 ブランチを作り（`lec07-start` を取り込んだ）、演習の STEP 1〜5 のコマンド（state のバケット作成、画面のビルド、`terraform init`・`plan`・`apply`、ログイン前の `curl`、ログの表示）をすべて実行した。plan を読んで手順書の 3 つの観点を確かめ、仮パスワードの送り直しも行った。月額試算の単価を AWS の料金 API で調べて計算し、この answer.md の文章を書いた。片付け（`terraform plan -destroy`・`terraform destroy`・`delete-state-bucket.sh`、残っていないことの確認）も行った
- **自分でやったこと**：資料を渡して、資料に沿って基礎を進めるよう頼んだ。AWS アクセスポータルの初回ログイン（検証コードの入力とパスワードの登録）と、AWS CLI のログインの許可（デバイスコードの確認）をブラウザで行った。アプリの画面に仮パスワードでログインして新しいパスワードを決め、画面から質問を 2 つ送って回答が返ることを確かめた。感想（「動いて興奮した」「試算・見積もりや運用が仕事で大事だと思った」）を Claude に伝え、講義の内容と結び付けて文章に整えてもらった。PR の内容を確認してマージする
- 自分で確かめた範囲：画面でのログインと、質問への回答が返ること。plan・ログ・料金の数字は、Claude が実行した出力をもとにしていて、自分ではまだコマンドを打っていない
- 正直に書くと、今回もほとんどを Claude に任せた。最終課題の前に、Codespaces で自分でコマンドを実行し直して復習する予定

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：**済**（2026-12-07。基礎だけで提出し、AWS を使い終えると決めたため）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`（先に `terraform plan -destroy` で `Plan: 0 to add, 0 to change, 36 to destroy.` を確かめた。CloudFront の削除に 3 分 14 秒かかった）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（state の過去の版 10 件と削除マーカー 5 件も削除された）
- 残っていないことの確認：AWS CLI で、S3（`simplechat` で始まるバケット）・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs（`/aws/lambda/simplechat`）・IAM ロール（`simplechat` で始まるもの）が、どれも 0 件であることを確かめた
- 発展1 はしていないので、Secrets Manager のシークレットはない。Codespaces は使っていない（自分の PC で作業した）ので、停止するものはない
