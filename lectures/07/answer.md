# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：12/10 の作業で apply まで済んでいたため、12/12 に再実行した plan は `No changes. Your infrastructure matches the configuration.` だった。作成時の plan ファイルは残っていないため、下のブロックは `terraform state show aws_lambda_function.chat`（アカウント ID を sed で伏せたもの）で代用する
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
# aws_lambda_function.chat:
resource "aws_lambda_function" "chat" {
    architectures                  = [
        "x86_64",
    ]
    arn                            = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat"
    code_sha256                    = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
    code_signing_config_arn        = null
    description                    = null
    filename                       = "./.build/chat_lambda.zip"
    function_name                  = "simplechat-chat"
    handler                        = "index.lambda_handler"
    id                             = "simplechat-chat"
    image_uri                      = null
    invoke_arn                     = "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat/invocations"
    kms_key_arn                    = null
    last_modified                  = "2026-12-10T02:26:23.775+0000"
    memory_size                    = 128
    package_type                   = "Zip"
    publish                        = false
    qualified_arn                  = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:$LATEST"
    qualified_invoke_arn           = "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:$LATEST/invocations"
    region                         = "us-east-1"
    reserved_concurrent_executions = -1
    response_streaming_invoke_arn  = "arn:aws:apigateway:us-east-1:lambda:path/2021-11-15/functions/arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat/response-streaming-invocations"
    role                           = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-chat-lambda-role"
    runtime                        = "python3.14"
    signing_job_arn                = null
    signing_profile_version_arn    = null
    skip_destroy                   = false
    source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
    source_code_size               = 4171
    source_kms_key_arn             = null
    tags_all                       = {
        "Environment" = "Dev"
        "ManagedBy"   = "Terraform"
        "Project"     = "simplechat"
    }
    timeout                        = 30
    version                        = "$LATEST"

    environment {
        variables = {
            "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
            "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
        }
    }

    ephemeral_storage {
        size = 512
    }

    logging_config {
        application_log_level = null
        log_format            = "Text"
        log_group             = "/aws/lambda/simplechat-chat"
        system_log_level      = null
    }

    tracing_config {
        mode = "PassThrough"
    }
}
```

- STEP 4 の apply の最後の行：12/10 に適用済み（そのときのターミナルの出力が残っていないため、行は貼れない。`terraform state list` で管理リソースが 36 件あることを確認した）
- STEP 4 の `cloudfront_distribution_id`：E2JNZBPJVQ5Q7G
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-11T16:27:24.238000+00:00 2026/12/11/[$LATEST]4fa976a85c8b48e5a3ba07bee1a4d1a5 Using model: us.amazon.nova-lite-v1:0
2026-12-11T16:27:25.560000+00:00 2026/12/11/[$LATEST]4fa976a85c8b48e5a3ba07bee1a4d1a5 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、AIモデルである私は現在の日付をリアルタイムで知ることができません。しかし、お持ちのデバイスで日付を確認することができます。\n\nスマートフォンやパソコンのホーム画面やデスクトップに日付が表示されていることが多いです。また、スマートフォンであれば、設定アプリ内の日付と時刻の設定画面で確認できます。パソコンの場合は、デスクトップの時計ウィジェルやタスクバーの時刻表示で確認できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 101, "totalTokens": 105, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-11T16:27:25.578000+00:00 2026/12/11/[$LATEST]4fa976a85c8b48e5a3ba07bee1a4d1a5 REPORT RequestId: edb03e67-44b1-4e44-8a4f-fa9b5717d457        Duration: 3113.52 ms    Billed Duration: 3398 ms        Memory Size: 128 MB     Max Memory Used: 90 MB      Init Duration: 284.31 ms
```

- 気づき・疑問：
  - AWS の認証情報がないまま `terraform init` を実行すると、S3 バックエンドが EC2 のメタデータ（IMDS）から認証情報を取ろうとして失敗した。新しいターミナルでは `export AWS_PROFILE=...` が必要
  - 作業をやり直しても plan は `No changes` になった。state を S3 に置いているので、Codespace 側の状態に関係なく、既存のリソースが正しく認識された
  - `Switching` の行は出ず、共有の Bedrock ではなく自分のアカウントの Bedrock で回答した
  - 日付を聞くと、モデルは現在の日付を知らないと答えた。日付などのリアルタイムの情報が要るときは、Lambda 側でプロンプトに入れる必要がある
  - 1 回目の呼び出しはコールドスタートで、Init Duration（約 0.28 秒）が加わり、全体で約 3.1 秒かかった。ほとんどは Bedrock の生成にかかった時間と考えられる

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 を行い（リソースは 12/10 に apply 済みのものを使用）、基礎の 4 項目（動作・公開範囲・構成・月額試算）を記録した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

**動作**

- 時刻：2026-12-12 01:27（JST）（ログでは 2026-12-11T16:27 UTC）に、画面から質問を 1 回送った
- 使ったモデル：`us.amazon.nova-lite-v1:0`（ログの `Using model:` の行）。`Switching` の行はなく、自分のアカウントの Bedrock で回答した
- トークン数：入力 4、出力 101、合計 105（`stopReason` は `end_turn`）
- 実行時間：Duration 3113.52 ms（課金は 3398 ms）、Init Duration 284.31 ms（コールドスタート）、Max Memory Used 90 MB / 128 MB

**公開範囲**

| 対象 | 誰が使えるか | 確かめたこと |
|---|---|---|
| 画面の URL（CloudFront） | URL を知っている人なら誰でも画面を開ける | S3 は一般公開を禁止していて（public access block）、CloudFront（OAC）経由でしか読めない |
| API（API Gateway） | Cognito のトークンを持つ、ログインした利用者だけ | ログインせずに `curl` で呼ぶと 401 が返る。このとき Lambda は呼ばれない |
| サインアップ | 誰もできない | 画面に Create Account がない。`allowed_emails` に書いたアドレスだけが Terraform で Cognito に登録される |

ログインしないとできないこと：チャットの送信（Lambda と Bedrock の呼び出し）。画面の読み込みはログインしなくてもできる。

**構成**（`terraform state list` より。data を除く管理リソースは 36 件で、plan の 36 to add と一致）

| 役割 | AWS のサービス | リソース |
|---|---|---|
| 画面の配信（CDN） | CloudFront | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`（S3 を CloudFront 経由でだけ読ませる） |
| 画面ファイルの保存 | S3 | `aws_s3_bucket.website`、`aws_s3_bucket_public_access_block.website`（一般公開の禁止）、`aws_s3_bucket_policy.website`（CloudFront からの読み取りだけ許可）、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`・`config_js`・`frontend["assets/..."]` ×2 |
| 利用者の認証 | Cognito | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`（allowed_emails のユーザー） |
| API の入口 | API Gateway | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`（Lambda へ）、`aws_api_gateway_authorizer.cognito`（トークンの検証）、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、CORS 用の `options`・`gateway_response` 一式 |
| アプリの処理 | Lambda | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`（API Gateway からの呼び出しを許可）、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`（ログを書く権限） |
| 回答の生成 | Bedrock | Bedrock 自体は Terraform では作らない。呼び出す権限を `aws_iam_role_policy.chat_lambda_bedrock`（InvokeModel と、共有ロールの AssumeRole）で付け、モデル ID は Lambda の環境変数 `MODEL_ID` で渡している |
| ログ | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` |

**月額試算**

- 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月
- 1 回あたりのトークン数：入力 4、出力 101（STEP 5 のログの `usage`）
- 単価（Nova Lite、us-east-1、On-Demand）：入力 $0.06 / 100 万トークン、出力 $0.24 / 100 万トークン
- 推論の月額 = 20,000 ×（4 × 0.06 ＋ 101 × 0.24）÷ 10⁶ ≈ **$0.49 / 月**
- 補足：入力の 4 トークンは「1 問だけで、会話の履歴がない」場合の値。会話を続けると、それまでのやりとりも入力に含まれる。平均で入力 500 トークン・出力 100 トークンと置くと、20,000 ×（500 × 0.06 ＋ 100 × 0.24）÷ 10⁶ ≈ $1.1 / 月
- この利用量だと推論の費用は月に数ドル以下で、Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金も無視できない大きさになりうる。金額は無料利用枠を引く前のもので、無料利用枠の条件は別に確かめる

- AI ツールを使った箇所と、自分で確かめた範囲：Claude に、エラー（IMDS の認証エラー、allowed_emails のバリデーション）の原因の切り分け、コマンドの案内、構成表の整理、月額の計算式の確認を手伝ってもらった。コマンドの実行と、plan・ログ・curl・`terraform state list` の結果の確認は自分で行った。単価は Amazon Bedrock の料金ページで確かめた
- 気づき・疑問：
  - 36 件のリソースのうち、API Gateway が 17 件と半分近くを占めていた。多くは CORS（OPTIONS）用の定義
  - 画面の JS・CSS はファイル名にハッシュが付いているので、画面を変えると S3 のオブジェクトの作成と削除が plan に出るはず
  - 1 回あたりの推論の費用はとても小さいが、会話の履歴が入力に積み重なるので、長い会話ほど費用が増えていく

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

- 片付けの状況：完了
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：Destroy complete! Resources: 36 destroyed.