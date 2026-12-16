---
title: "AIレーダー日報：2026-12-06"
date: 2026-12-06
category: radar
cadence: daily
radarFormat: 2
lang: ja
plainSummary: "OpenAIとAnthropicは自社の耐量子暗号への移行を2027年上半期に前倒しする。英MI6長官は先端モデルのリリース前の独立評価を要請。GitHub Agentic Workflowsでは古いルーティング設定がコンパイルエラーになる。"
tags: []
coverImage: /images/radar/daily-ai-radar-2026-12-06.ja-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-06.ja-6890eaf23d826d4a08a478f18f9f2b894e80d966712d73d768c3e6cead4a1ede.mp3
audioDuration: 1162
audioSize: 9294620
audioNotice: 音声は本号の日本語本文をもとにNotebookLMが生成しました。
draft: false
---

対象期間：2026-12-05 12:00〜2026-12-06 12:00（日本時間。開始時刻は含まず、終了時刻は含む）。

## 今日の重要な変化

- [OpenAIとAnthropicは自社のシステムを耐量子暗号へ移す計画を前倒しする。両社の完了目標は2027年上半期で、重要なシステムはさらに早く移行する。](#radar-cryptography-migration-followup)
- [英MI6長官は、重みを公開するモデルにもリリース前の独立評価が必要だと訴えた。](#radar-doha-pre-release)
- [GitHub Agentic Workflowsの設定検証が変わった。共有設定に古いルーティング指定が残っていても、コンパイルは失敗する。](#radar-gh-aw-routing)


## 産業とガバナンス

### 続報｜OpenAIとAnthropic、自社の耐量子暗号への移行を2027年上半期に前倒し

<a id="radar-cryptography-migration-followup"></a>

- 出典：OpenAI / Anthropic
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-05
- リンク：https://openai.com/index/joint-statement-recent-advances-cryptography/
- 要約：米政府が12月2日に言及した発見について、OpenAIとAnthropicは共同声明を出した。両社によると、ここ数カ月にそれぞれ未公開モデルをテストし、インターネットで使われる一部の暗号技術に以前から存在していた数学的な弱点を別々に見つけた。今回具体化したのは移行の日程だ。両社は数年先を見込んでいた自社システムの耐量子暗号への移行完了を2027年上半期に前倒しし、重要なシステムはさらに早く移行する。ほかの運用者に新たな期限を設けるものではない。両社は、今回の発見は米国立標準技術研究所（NIST）の耐量子暗号標準に影響せず、Anthropicが最近出した格子暗号の論文とも無関係で、一般に差し迫った脅威をもたらすものではないとしている。手法や発見の正確な時期は公表しておらず、この声明だけで現行の暗号を破れることが独立に実証されたわけではない。

### 英MI6長官、重みを公開するモデルにもリリース前の独立評価を要請

<a id="radar-doha-pre-release"></a>

- 出典：GOV.UK / Blaise Metreweli
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-05
- リンク：https://www.gov.uk/government/speeches/speech-by-blaise-metreweli-chief-of-sis-5-december-2026
- 要約：英国の秘密情報部（MI6）のブレイズ・メトレウェリ長官はドーハ・フォーラムで、最先端のモデルや高度なモデルの開発者に対し、モデルごとに可否を決めるのではなく、独立した評価者がリリース前にテストできるようにすることを求めた。特に重みを公開するモデルも対象に挙げた。いったん配布した重みを回収するのは難しいからだ。システムに任せる範囲は監督の下で段階的に広げ、重大な結果を伴う判断には人間が責任を負うべきだとも述べた。英国で施行された規制ではなく、開発者への呼びかけだ。

## プロダクトと実際の導入

### Antigravity の週間アクティブユーザーが500万人に。Gemini の利用枠をリセット

<a id="radar-antigravity-usage-reset"></a>

- 出典：Varun Mohan / Sundar Pichai
- 情報経路：X
- エビデンス区分：公式発表
- 初出日：2026-12-05
- リンク：https://x.com/_mohansolo/status/2129336314948681895
- 要約：Antigravity の開発に携わる Varun Mohan 氏は、同ツールの週間アクティブユーザーが500万人に達したと明かし、Gemini の利用枠をリセットすると発表した。Google の Sundar Pichai CEO も[この投稿を引用](https://x.com/sundarpichai/status/2129340863381942277)し、自分の利用枠のリセットに言及した。500万人は開発側が公表した週間利用者数で、有料会員数ではない。今回のリセットは、利用上限の恒久的な引き上げを意味しない。

### Ollama 0.40.22、MLXでは再起動後も長い会話の計算を再開。初期設定でディスクに保存

<a id="radar-ollama-mlx-cache"></a>

- 出典：Ollama
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-12-05
- リンク：https://github.com/ollama/ollama/releases/tag/v0.40.22
- 要約：OllamaのMLXランタイムでは、モデルを切り替えたりOllamaを再起動したりした後でも、前回のチェックポイントが残っていれば、長い会話のプロンプトを最初から処理し直さずに計算を再開できる。その代わり、使っていない会話の計算状態を初期設定でディスクに保存する。キャッシュは24時間使わないと期限が切れ、全モデルと全ビルドで使える容量はファイルシステム全体の10％まで。空き容量を少なくとも5％確保する。[このバージョンのFAQ](https://github.com/ollama/ollama/blob/v0.40.22/docs/faq.mdx)によれば、`OLLAMA_KV_CACHE_DISK_SIZE` を `0` にするとこのディスクキャッシュを無効にできる。24時間の期限は推論用キャッシュのもので、チャット履歴が1日後に消えるという意味ではない。

## 構築と運用

### GitHub Agentic Workflows 1.4.8、共有設定に古いルーティング指定が残るとコンパイルに失敗

<a id="radar-gh-aw-routing"></a>

- テーマ：構築と運用
- 出典：GitHub Agentic Workflows
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-12-05
- リンク：https://github.com/github/gh-aw/releases/tag/v1.4.8
- 要約：ワークフローで `goal: cost-speed` を使っているチームは、更新前に読み込み先の共有ファイルも確認したい。GitHub はこの指定を廃止したため、共有ファイルだけに残っていてもコンパイルに失敗する。対象リポジトリの指定に旧フィールドの `repos` と `allowed-repos` を併記した場合も検証で弾かれるので、前者を削除する。作業キューのプロジェクトモードは Projects API からラベル付きのタスク Issue に切り替わり、`issues: false` と併用できなくなった。

### Xinference 5.0.0、コンソールから自然言語でモデルを起動

<a id="radar-xinference-five"></a>

- テーマ：構築と運用
- 出典：Xorbits / Xinference
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-12-05
- リンク：https://github.com/xorbitsai/inference/releases/tag/v5.0.0
- 要約：クラスタ管理者は、空いているリソースを尋ねたうえで、構成の提案からモデルの起動、進捗確認までを内蔵アシスタントに頼める。プロジェクトの説明によると、Xagent を使うこの機能にはログイン中のユーザーの権限が適用される。起動権限があれば、空き状況を尋ねた同じ会話で実際にリソースを使い始められる。導入前に、権限の異なるアカウントで照会と起動をそれぞれ試しておきたい。

### LocalAI 5.2.0、ファイル受信から複数の処理を実行。送信前の承認は初期設定でオフ

<a id="radar-localai-automation"></a>

- テーマ：構築と運用
- 出典：LocalAI
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-12-05
- リンク：https://github.com/mudler/LocalAI/releases/tag/v5.2.0
- 要約：例えば報告書が届いたら、Automations でファイルを読み込み、エージェントに要約させ、条件に応じて送信するかどうかを分けられる。前のステップの結果を次に渡したり、項目ごとに処理を繰り返したりできる。開発元によると承認は初期設定でオフだ。下書きは自動で作り、送るかどうかは人が決める運用なら、送信ステップで承認を有効にする必要がある。既存の単一ステップのトリガーも引き続き使える。

### datasette-llm 0.2a0：Datasetteを入れた環境でLLMのCLIを実行

<a id="radar-datasette-llm-02a0"></a>

- 出典：Datasette / Simon Willison
- 情報経路：GitHub、ブログ
- エビデンス区分：プロジェクト説明
- 初出日：2026-12-05
- リンク：https://github.com/datasette/datasette-llm/releases/tag/0.2a0
- 要約：Datasetteのプラグイン `datasette-llm` が0.2a0（アルファ版）を公開し、`datasette llm` サブコマンドが加わった。`uv tool` や `pipx` でDatasetteをインストールし、単独の `llm` コマンドが `PATH` にない場合でも、Datasetteと同じ環境で既存のLLM CLIを使ってモデルサービスのAPIキーを設定できる。変わったのはこのプラグインで、同日にSimon WillisonがSQLiteのデモで使ったDatasette Agent自体は公開済みであり、新版の発表ではない。

  OpenTelemetryと連携すると、`prompt()` と `chain()` の呼び出しを追跡できる。用途、モデルID、操作主体（actor）の有無、キャンセルや呼び出しの打ち切り、失敗時の例外の型を記録し、入力と出力のトークン数は用途とモデル別のヒストグラムに集計する。プロンプトや応答の本文、操作主体の詳細はこのトレース記録（スパン）に含まれないが、アプリのほかのログやモデル提供元でのデータの扱いは別に確認する必要がある。

## 能力とエビデンス

### OpenAI の研究者、事前学習の指標「対数パープレキシティ」を11モデル分追加公表

<a id="radar-openai-clark-log-perplexity"></a>

- 出典：OpenAI / Aidan Clark
- 情報経路：X
- エビデンス区分：公表資料
- 初出日：2026-12-05
- リンク：https://x.com/_aidan_clark_/status/2129076217538367724
- 要約：Aidan Clark 氏は従来の[グラフに11モデル分の測定値を追加した](https://pbs.twimg.com/media/HYv-vbLbgAAWH08?format=jpg&name=large)。GPT-6 Sol、GPT-6.1 Sol、GPT-6.2 Sol の対数パープレキシティはそれぞれ0.838、0.788、0.772だった。[OpenAI が先に示した測定方法](https://openai.com/index/perplexity-and-intelligence/)では、値が低いほど、評価用に取り分けた社内コードで次のトークンをより正確に予測できる。コーディング課題の成功率を示すものではなく、他社モデルとの単純比較にも使えない。

<!-- radar-visual:aidan-clark-log-ppl-graph -->
[![モデルのリリース時期と事前学習の対数パープレキシティ。青線は既発表の値、橙色のひし形は追加された値。](<https://pbs.twimg.com/media/HYv-vbLbgAAWH08?format=jpg&name=large>)](<https://pbs.twimg.com/media/HYv-vbLbgAAWH08?format=jpg&name=large>)

*右側の橙色の一覧で、Sol 系列3世代の値が順に下がっています。同じ社内コード評価用データで次のトークンを予測する指標で、プログラム全体を書ける割合ではありません。 画像出典：[Aidan Clark / OpenAI](https://x.com/_aidan_clark_/status/2129076217538367724)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:aidan-clark-log-ppl-graph -->

### Google DeepMind が既存論文の Lean 4 形式化データを順次公開

<a id="radar-deepmind-formal-papers-import"></a>

- 出典：Google DeepMind
- 情報経路：GitHub
- エビデンス区分：公表資料
- 初出日：2026-12-05
- リンク：https://github.com/google-deepmind/formal-papers-2026/commit/18792c65c1a00793f457747d168fb4eef3dd5513
- 要約：Google DeepMind の [Formal Papers](https://github.com/google-deepmind/formal-papers/blob/642cfe616ff9cac7357068d0bb3f4043ef4a7be6/README.md) は、既刊論文を AI で Lean 4 が検査できる形にする取り組みだ。対象期間内の変更として、[2025年分](https://github.com/google-deepmind/formal-papers-2025/commit/dbf4993261a477ad5c76c1189d1617b5ef27e5e4)と2026年分のリポジトリへの初回取り込みを確認できる。公開されたのは既存論文を形式化した資料であり、新たな数学上の成果ではない。Lean のカーネル検査に通っても、原著論文の主張が正確に表現されているとは限らない。

## 深掘り

### MiniMaxの金融エージェント評価、手順が正しければ責任者は承認できるか

<a id="radar-minimax-fle"></a>

- テーマ：能力とエビデンス
- 出典：MiniMax
- 情報経路：公式
- エビデンス区分：著者の研究
- 初出日：2026-12-05
- リンク：https://www.minimax.io/blog/finance-last-exam
- 要約：MiniMaxの12月5日付の記事「Finance Last Exam」を読み返すと、同じ成果物でも採点方法によって評価が大きく変わることが分かる。研究チームはオフライン環境で8モデルに28の金融業務を課した。簡潔な指示だけを与え、各評価項目を重み付けして採点すると、8モデルの平均は49.8点だった。実務経験の豊富な専門家が28課題のうち27課題に設けた計89の必須条件を反映すると、平均は27.6点、最高でも38.3点にとどまった。いずれも100点満点の得点で、責任者が承認した割合ではない。

  この種のエージェントを評価するときは、ほかの手順の出来を見る前に、どんな誤りが一つでもあれば報告書全体が使えなくなるかを洗い出したい。評価方法と機密情報を除いた課題概要、順位表は公表されたが、実行可能な課題一式は非公開で、第三者がそのまま全評価を再現することはできない。

### FantasticML：正解率が同じく1ポイント伸びても、上限との差はどれだけ縮まったか

<a id="radar-fantasticml-gap"></a>

- テーマ：能力とエビデンス
- 出典：Berkeley AI Research
- 情報経路：ブログ
- エビデンス区分：著者の研究
- 初出日：2026-12-05
- リンク：https://bair.berkeley.edu/blog/2026/12/05/fantasticml/
- 要約：正解率が90％から91％に上がると、元の誤りの1割がなくなる。98％から99％なら半分だ。これは FantasticML の採点の考え方を説明する例だ。チームが490のベンチマークで5,967件の記録を調べたところ、上限に近づくほど記録の伸び幅は小さくなる一方、残った差を縮める割合はおおむね一定だった。

  著者らは12月2日に[プレプリント](https://arxiv.org/abs/2612.03329)を提出し、5日にBAIRで評価方法を解説した。48の課題にはそれぞれ少なくとも2人の専門家が関わり、比較対象の手法を再現した。チームの試算では、モデル一つを全課題で評価するだけで H100 換算で約3,000 GPU 時間を要する。

<!-- radar-visual:bair-fantasticml-expert-workflow -->
[![FantasticML の課題作成手順。専門家が範囲を定め、実験計画を立て、GPU で再現・比較した後、専門家が再点検する。](<https://bair.berkeley.edu/static/blog/fantasticml/workflow_build.png>)](<https://bair.berkeley.edu/static/blog/fantasticml/workflow_build.png>)

*左から四段階を追うと、実装と実験の実行はツールで支援できますが、問いの選定、比較条件、結果の妥当性は専門家が確認することが分かります。順位表ではなく課題の作成手順です。 画像出典：[Berkeley Artificial Intelligence Research / FantasticML](https://bair.berkeley.edu/blog/2026/12/05/fantasticml/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:bair-fantasticml-expert-workflow -->

### ByteByteGo：GraphRAGは情報の探し方、Agentic RAGは検索を続けるかの判断

<a id="radar-bytebytego-rag-paths"></a>

- テーマ：構築と運用
- 出典：ByteByteGo
- 情報経路：Newsletter
- エビデンス区分：見解・推論
- 初出日：2026-12-05
- リンク：https://blog.bytebytego.com/p/ep235-classic-rag-graphrag-and-agentic
- 要約：ByteByteGoが検索拡張生成（RAG）を三つの例で解説する。従来型の例では文書を断片に分割し、ベクトル検索で得た断片をモデルに渡す。GraphRAGの例では知識を実体と関係で整理し、関連するノード、関係、部分グラフを探す。Agentic RAGではエージェントがツールを選び、根拠が足りなければクエリを練り直して再検索する。グラフは知識の表し方と検索の仕方を変え、エージェントのループは検索を続けるか止めるかを決める。エージェントにグラフ検索を使わせるなど、両方を組み合わせられる。新しい構成の発表でも、速度や精度の比較実験でもない。採用を考えるなら、自分たちの質問で、グラフの構築・保守や追加の検索によって必要な根拠がどれだけそろい、応答時間やコストがどれだけ増えるかを比べたい。

<!-- radar-visual:bytebytego-three-rag-paths -->
[![左から文書の断片を探す従来のRAG、グラフを検索するGraphRAG、結果を点検して計画に戻れるAgentic RAGの流れ。](<https://substackcdn.com/image/fetch/$s_!zwWQ!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8790e606-3b83-43d9-85e6-b3fb3d056fcc_1695x2048.png>)](<https://substackcdn.com/image/fetch/$s_!zwWQ!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8790e606-3b83-43d9-85e6-b3fb3d056fcc_1695x2048.png>)

*右の列で結果の点検から計画に戻る破線をたどると、根拠が足りなければ探し方を変えて再試行できると分かります。中央の列のグラフも右の列では検索手段の一つで、両者は併用できます。 画像出典：[ByteByteGo / EP235](https://blog.bytebytego.com/p/ep235-classic-rag-graphrag-and-agentic)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:bytebytego-three-rag-paths -->
