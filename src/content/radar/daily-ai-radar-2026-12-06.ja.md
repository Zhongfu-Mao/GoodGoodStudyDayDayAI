---
title: "AIレーダー日報：2026-12-06"
date: 2026-12-06
category: radar
cadence: daily
radarFormat: 2
lang: ja
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-06.ja.mp3
audioDuration: 971
audioSize: 7770950
audioNotice: 本号の音声は、確定した日本語原稿をもとにNotebookLMで生成しました。
coverImage: /images/radar/daily-ai-radar-2026-12-06.ja-infographic.webp
plainSummary: "OpenAIとAnthropicは自社の耐量子暗号への移行を2027年上半期に前倒しし、重要システムはさらに早く完了させる。Datasetteのプラグイン新版は同じ環境でLLMのCLIを使え、トークン使用量も計測できる。"
tags: []
---

対象期間：2026-12-05 12:00〜2026-12-06 12:00（日本時間。開始時刻は含まず、終了時刻は含む）。

## 今日の重要な変化

- [OpenAIとAnthropicは自社のシステムを耐量子暗号へ移す計画を前倒しする。両社の完了目標は2027年上半期で、重要なシステムはさらに早く移行する。](#radar-cryptography-migration-followup)
- [Datasetteのプラグイン新版では、Datasetteをインストールした環境の中でLLMのCLIを使える。OpenTelemetryと連携すれば、入出力のトークン数を用途とモデル別に把握できる。](#radar-datasette-llm-02a0)

## 産業とガバナンス

### 続報｜OpenAIとAnthropic、自社の耐量子暗号への移行を2027年上半期に前倒し

<a id="radar-cryptography-migration-followup"></a>

- 出典：OpenAI / Anthropic
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-05
- リンク：https://openai.com/index/joint-statement-recent-advances-cryptography/
- 要約：米政府が12月2日に言及した発見について、OpenAIとAnthropicは共同声明を出した。両社によると、ここ数カ月にそれぞれ未公開モデルをテストし、インターネットで使われる一部の暗号技術に以前から存在していた数学的な弱点を別々に見つけた。今回具体化したのは移行の日程だ。両社は数年先を見込んでいた自社システムの耐量子暗号への移行完了を2027年上半期に前倒しし、重要なシステムはさらに早く移行する。ほかの運用者に新たな期限を設けるものではない。両社は、今回の発見は米国立標準技術研究所（NIST）の耐量子暗号標準に影響せず、Anthropicが最近出した格子暗号の論文とも無関係で、一般に差し迫った脅威をもたらすものではないとしている。手法や発見の正確な時期は公表しておらず、この声明だけで現行の暗号を破れることが独立に実証されたわけではない。

## 構築と運用

### datasette-llm 0.2a0：Datasetteを入れた環境でLLMのCLIを実行

<a id="radar-datasette-llm-02a0"></a>

- 出典：Datasette / Simon Willison
- 情報経路：GitHub、ブログ
- エビデンス区分：プロジェクト説明
- 初出日：2026-12-05
- リンク：https://github.com/datasette/datasette-llm/releases/tag/0.2a0
- 要約：Datasetteのプラグイン `datasette-llm` が0.2a0（アルファ版）を公開し、`datasette llm` サブコマンドが加わった。`uv tool` や `pipx` でDatasetteをインストールし、単独の `llm` コマンドが `PATH` にない場合でも、Datasetteと同じ環境で既存のLLM CLIを使ってモデルサービスのAPIキーを設定できる。変わったのはこのプラグインで、同日にSimon WillisonがSQLiteのデモで使ったDatasette Agent自体は公開済みであり、新版の発表ではない。

  OpenTelemetryと連携すると、`prompt()` と `chain()` の呼び出しを追跡できる。用途、モデルID、操作主体（actor）の有無、キャンセルや呼び出しの打ち切り、失敗時の例外の型を記録し、入力と出力のトークン数は用途とモデル別のヒストグラムに集計する。プロンプトや応答の本文、操作主体の詳細はこのトレース記録（スパン）に含まれないが、アプリのほかのログやモデル提供元でのデータの扱いは別に確認する必要がある。

## 深掘り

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
