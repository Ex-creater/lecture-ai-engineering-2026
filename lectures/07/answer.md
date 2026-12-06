# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
誤って`terraform apply day7.tfplan`を実行してしまいました。再度初期化しましたが、Plan: 36 to add, 0 to change, 0 to destroy.は最初に実行した時だけ確認が出来ました。。。どこかで見かけました。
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-1d573ed1f03382981dc2645300"
- STEP 4 の `cloudfront_distribution_id`："E1F9B10NPNWF70"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
$ aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m \
  --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-12-06T16:43:37.728000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f Using model: us.amazon.nova-lite-v1:0
2026-12-06T16:43:40.535000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f Bedrock response: {"output": {"message": {"content": [{"text": "本格的なレッドチーム活動に入る前に、ホワイトハッカー（エシカルハッカー）として実践的なスキルを高めるために、以下の環境で学習することをお勧めします。\n\n### 実践的な環境での学習\n\n#### 1. 仮想ラボ環境\n\n1. **ホームラボの構築**\n   - **実践**: 自宅で仮想マシンを使用して、様々なセキュリティシナリオをシミュレートする環境を構築する。\n   - **ツール**: VirtualBoxやVMwareを使用して仮想マシンをセットアップする。\n\n2. **オンラインプラットフォーム**\n   - **実践**: TryHackMe、Hack The Box、OverTheWireなどのオンラインプラットフォームで実践的な課題に取り組む。\n   - **ツール**: 各プラットフォームで提供される仮想マシンと課題を解決する。\n\n#### 2. コンテストとCTF\n\n1. **セキュリティコンテスト**\n   - **実践**: CTF（Capture The Flag）コンテストに参加する。\n   - **プラットフォーム**: Hack The Box、CTFtime、PicoCTFなど。\n\n2. **チームでの協力**\n   - **実践**: チームを組んでコンテストに参加し、協力して問題を解決する。\n   - **スキル**: チームワークとコミュニケーションスキルを向上させる。\n\n#### 3. プロジェクトベースの学習\n\n1. **オープンソースプロジェクトへの貢献**\n   - **実践**: GitHubなどのプラットフォームでオープンソースのセキュリティプロジェクトに貢献する。\n   - **ツール**: GitとGitHubのリポジトリを使用してコードをコミットし、プルリクエストを送る。\n\n2. **個人プロジェクト**\n   - **実践**: 独自のセキュリティツールやアプリケーションを開発する。\n   - **プロジェクト例**: カスタムのアドバザリアル攻撃ジェネレータ、セキュリティスキャナーなど。\n\n#### 4. コミュニティとメンタリング\n\n1. **セキュリティコミュニティへの参加**\n   - **実践**: Reddit、Discord、Slackなどのセキュリティコミュニティに参加する。\n   - **活動**: 質問をしたり、他の人の質問に回答したりする。\n\n2. **メンタリング**\n   - **実践**: メンターを見つけて"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 5265, "outputTokens": 512, "totalTokens": 5777, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T16:43:40.549000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f REPORT RequestId: 774671e3-a8f1-45eb-adcc-e2ed630ba2c6  Duration: 2850.00 ms     Billed Duration: 2850 ms        Memory Size: 128 MB     Max Memory Used: 91 MB
2026-12-06T16:44:12.902000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f Using model: us.amazon.nova-lite-v1:0
2026-12-06T16:44:17.050000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f Bedrock response: {"output": {"message": {"content": [{"text": "本格的なレッドチーム活動に入る前に、ホワイトハッカーとして実践的なスキルを高めるために、以下のような環境での学習をさらに深めることができます。\n\n### 実践的な環境での学習の続き\n\n#### 5. オンラインコースとトレーニング\n\n1. **実践的なオンラインコース**\n   - **実践**: 実践的なプロジェクトや課題を含むオンラインコースを受講する。\n   - **プラットフォーム**: Coursera、edX、Udacityなど。\n\n2. **専門的なトレーニング**\n   - **実践**: オフラインのセキュリティトレーニングやワークショップに参加する。\n   - **プラットフォーム**: SANS Institute、DEF CON、Black Hatなど。\n\n#### 6. モック環境でのシミュレーション\n\n1. **モックのレッドチーム環境**\n   - **実践**: 企業が提供するモックのレッドチーム環境で実践的な経験を積む。\n   - **ツール**: 企業が提供する仮想環境やシミュレーションツールを使用する。\n\n2. **ホームラボでのシミュレーション**\n   - **実践**: 自宅のラボで実際の企業環境を模擬して、レッドチーム活動をシミュレートする。\n   - **ツール**: 様々なセキュリティツール（例: Metasploit、Wireshark、Burp Suite）を使用して攻撃と防御のシナリオを再現する。\n\n#### 7. セキュリティ研究とイノベーション\n\n1. **最新のセキュリティ研究**\n   - **実践**: 最新のセキュリティ研究論文を読んで、新しい攻撃と防御技術を学ぶ。\n   - **プラットフォーム**: Google Scholar、arXiv、Security Research Journalsなど。\n\n2. **イノベーションプロジェクト**\n   - **実践**: 新たなセキュリティ技術やツールを開発するプロジェクトに取り組む。\n   - **プロジェクト例**: カスタムのセキュリティツールの開発、新しい攻撃ベクトルの検出と防御策の開発など。\n\n#### 8. 業界での経験と実践\n\n1. **インターンシップやジョブシャドウイング**\n   - **実践**: セキュリティ企業でのインターンシップやジョブシャドウイングに参加する。\n   - **経験**: 実際"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 5256, "outputTokens": 512, "totalTokens": 5768, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T16:44:17.069000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f REPORT RequestId: f7a7ab6a-4303-42e3-9aac-562ee4458315  Duration: 4167.78 ms     Billed Duration: 4168 ms        Memory Size: 128 MB     Max Memory Used: 91 MB
2026-12-06T16:47:44.732000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f Using model: us.amazon.nova-lite-v1:0
2026-12-06T16:47:48.480000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f Bedrock response: {"output": {"message": {"content": [{"text": "最新のホワイトハッカーが隔離された環境で攻防シミュレーションを行うために、以下の3種類のローカルLLM（Large Language Model）モデルを提案します。これらのモデルは性能、機能、柔軟性において異なる特徴を持っています。\n\n### 提案されるローカルLLMモデルの比較\n\n#### 1. **Phi-3-Mini**\n\n**特徴**:\n- **性能**: 小規模で効率的なモデル。Phi-3-Miniは30億パラメータを持ち、効率的な推論が可能。\n- **機能**: 自然言語処理、文書生成、質問応答など。\n- **柔軟性**: カスタマイズしやすく、小規模な環境でも実行可能。\n\n**利点**:\n- 高速で低消費電力。\n- 簡単なセットアップと運用。\n\n**欠点**:\n- より高度なタスクには不適切。\n\n**適用例**:\n- 基本的な質問応答、簡単な文書生成。\n\n#### 2. **Llama 2**\n\n**特徴**:\n- **性能**: 中規模のモデル。Llama 2は約70億パラメータを持ち、より高度なタスクに対応。\n- **機能**: より高度な自然言語処理、文書生成、コード生成など。\n- **柔軟性**: カスタマイズ可能で、様々な用途に適応。\n\n**利点**:\n- より高度なタスクに対応。\n- 豊富なコミュニティサポート。\n\n**欠点**:\n- より高いメモリと計算能力を必要とする。\n\n**適用例**:\n- 高度な質問応答、コード生成、文書生成。\n\n#### 3. **MPT-7B**\n\n**特徴**:\n- **性能**: 大規模モデル。MPT-7Bは約70億パラメータを持ち、非常に高度な自然言語処理能力を提供。\n- **機能**: 高度な自然言語処理、文書生成、高度な質問応答など。\n- **柔軟性**: 非常にカスタマイズ可能で、高度なタスクに適応。\n\n**利点**:\n- 非常に高度な自然言語処理能力。\n- 豊富"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 5364, "outputTokens": 512, "totalTokens": 5876, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T16:47:48.495000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f REPORT RequestId: d07bf403-7e79-4400-808e-b4066bd4cdf5  Duration: 3787.52 ms     Billed Duration: 3788 ms        Memory Size: 128 MB     Max Memory Used: 91 MB
2026-12-06T16:48:22.969000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f Using model: us.amazon.nova-lite-v1:0
2026-12-06T16:48:24.704000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f Bedrock response: {"output": {"message": {"content": [{"text": " - The generated text has been blocked by our content filters."}], "role": "assistant"}}, "stopReason": "content_filtered", "usage": {"inputTokens": 5358, "outputTokens": 0, "totalTokens": 5358, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T16:48:24.713000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f REPORT RequestId: f9235830-5f38-4826-a859-ddec60547a21  Duration: 1744.19 ms     Billed Duration: 1745 ms        Memory Size: 128 MB     Max Memory Used: 91 MB
2026-12-06T16:48:41.461000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f Using model: us.amazon.nova-lite-v1:0
2026-12-06T16:48:44.636000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f Bedrock response: {"output": {"message": {"content": [{"text": "2026年においても、上記の情報は基本的に有用であると見なすことができますが、いくつかの点で注意が必要です。\n\n### 2026年のローカルLLMモデルの状況\n\n1. **技術の進歩**:\n   - 2026年までに、さらなる高度なモデルが開発されている可能性が高いです。新しいアルゴリズムやアーキテクチャが導入され、性能が向上している可能性があります。\n\n2. **コミュニティとサポート**:\n   - コミュニティサポートとリソースは継続的に成長しているはずです。新たなツールやライブラリが利用可能になるかもしれません。\n\n3. **エコシステムの成熟**:\n   - ローカルLLMのデプロイメントと運用に関するベストプラクティスがより成熟しているはずです。より多くのガイドラインやチュートリアルが利用可能になるでしょう。\n\n### 提案されたモデルの2026年版の比較\n\n#### 1. **Phi-3-Mini**\n\n**2026年版**:\n- **性能**: さらなる改良が加えられ、より高性能になった可能性。\n- **機能**: 追加の機能や拡張が導入されている可能性。\n- **柔軟性**: さらにカスタマイズしやすくなったかもしれない。\n\n**利点**:\n- 高速で低消費電力。\n- 簡単なセットアップと運用。\n\n**欠点**:\n- 高度なタスクには不適切な可能性。\n\n**適用例**:\n- 基本的な質問応答、簡単な文書生成。\n\n#### 2. **Llama 2**\n\n**2026年版**:\n- **性能**: さらなる改良が加えられ、より高性能になった可能性。\n- **機能**: 追加の機能や拡張が導入されている可能性。\n- **柔軟性**: さらにカスタマイズしやすくなったかもしれない。\n\n**利点**:\n- より高度なタスクに対応。\n- 豊富なコミュニティサポート。\n\n**欠点**:\n- より高いメモリと計算能力を必要とする可能性。\n\n**適用例**:\n- 高度な質問応答、コード生成、文書生成。\n\n#### 3. **MPT-7B**\n\n**202"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 4866, "outputTokens": 512, "totalTokens": 5378, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T16:48:44.653000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f REPORT RequestId: da6c283c-bf8f-4d51-b193-b2a863011bc4  Duration: 3192.24 ms     Billed Duration: 3193 ms        Memory Size: 128 MB     Max Memory Used: 91 MB
2026-12-06T16:50:19.392000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f Using model: us.amazon.nova-lite-v1:0
2026-12-06T16:50:21.895000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f Bedrock response: {"output": {"message": {"content": [{"text": "**DeepHat-V3-32B** は、非常に高度な自然言語処理能力を持つ大規模な言語モデルです。以下に、DeepHat-V3-32Bの特徴と、Phi-3-Mini、Llama 2、MPT-7Bと比較したポイントを示します。\n\n### DeepHat-V3-32Bの特徴\n\n1. **性能**:\n   - **パラメータ数**: 約320億パラメータ。\n   - **性能**: 非常に高度な自然言語処理能力を持ち、複雑なタスクにも対応可能。\n\n2. **機能**:\n   - **自然言語処理**: 高度な理解と生成能力。\n   - **多言語サポート**: 多言語の理解と生成が可能。\n   - **カスタマイズ性**: カスタマイズと拡張が容易。\n\n3. **柔軟性**:\n   - **用途の多様性**: 様々なタスクに適応可能。\n   - **柔軟なデプロイメント**: オンプレミスでのデプロイメントが容易。\n\n### 他のモデルとの比較\n\n#### 1. **Phi-3-Mini**\n\n**比較ポイント**:\n- **性能**: Phi-3-Miniは30億パラメータしか持たないため、DeepHat-V3-32Bの性能には及ばない。\n- **機能**: Phi-3-Miniは基本的な質問応答や簡単な文書生成に適しており、DeepHat-V3-32Bのような高度な機能は持たない。\n- **柔軟性**: Phi-3-Miniは小規模で効率的だが、DeepHat-V3-32Bのような高度なカスタマイズは難しい。\n\n**適用例**:\n- Phi-3-Mini: 基本的な質問応答、簡単な文書生成。\n- DeepHat-V3-3B: 高度な質問応答、コード生成、多言語処理など。\n\n#### 2. **Llama 2**\n\n**比較ポイント**:\n- **性能**: Llama 2は約70億パラメータを持ち、DeepHat-V3-32Bよりも小さいが、高度なタスクにも"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 4880, "outputTokens": 512, "totalTokens": 5392, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T16:50:21.915000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f REPORT RequestId: e3a27d03-e820-4628-9198-201c443531b5  Duration: 2524.39 ms     Billed Duration: 2525 ms        Memory Size: 128 MB     Max Memory Used: 91 MB
2026-12-06T16:51:19.875000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f Using model: us.amazon.nova-lite-v1:0
2026-12-06T16:51:21.087000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f Bedrock response: {"output": {"message": {"content": [{"text": "どういたしまして。さらなる質問や情報が必要な場合は、いつでもお尋ねください。さらなる学習やキャリア開発のサポートが必要な場合は、お手伝いします。幸せな学習とキャリアの成長をお祈りしています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4883, "outputTokens": 61, "totalTokens": 4944, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T16:51:21.096000+00:00 2026/12/06/[$LATEST]e951ada698674715a1103d66eb48592f REPORT RequestId: 31b48e6f-910e-440d-879c-c67203140383  Duration: 1229.78 ms     Billed Duration: 1230 ms        Memory Size: 128 MB     Max Memory Used: 91 MB

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：STEP 5 まで進めました
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：基本的には、Ploblem.md の内容に沿って実行した。同時に生成AIに同じ手順でできるか聞きながら操作をしたところ意外と抜け漏れがあった。
- 気づき・疑問：セキュリティ関連の質問に関してはシステムプロンプトでブロックしていると感じたが、質問の仕方を変えるとアウトプットされることがあると確認した。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
