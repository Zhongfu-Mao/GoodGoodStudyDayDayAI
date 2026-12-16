---
title: "AIレーダー日報：2026-11-27"
date: 2026-11-27
category: radar
cadence: daily
radarFormat: 2
lang: ja
draft: false
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-27.ja-infographic.webp
---


対象期間：2026-11-26 12:00から2026-11-27 12:00まで（日本時間、開始を含まず終了を含む）。

## 今日の重要な変化

- [アマダと日立、工場の自律運転に先立って計画変更を支援](#radar-amada-hitachi-factory)
- [通信制限が効かなければサンドボックスを作成しない](#radar-hf-hub-network-policy)
- [文書解析の公開レシピ：合成データ、検証可能な訓練、難所の再読](#radar-nemotron-parse-open-data-finetuning)

## プロダクトと実際の導入

### 急な納期変更にどう対応するか。アマダと日立が工場での判断支援を検証

<a id="radar-amada-hitachi-factory"></a>

- 出典：Hitachi / PR TIMES
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-26
- リンク：https://prtimes.jp/main/html/rd/p/000000084.000141666.html
- 要約：アマダと日立が11月26日に公表したのは、工場運営と保守サービスの二つの実証だ。工場側では納期の急な変更に応じた生産計画の調整を手伝い、機械のトラブルには原因の候補、確認手順、対処法を示す。保守側では、同じ事例がない場合にも蓄積した知識から復旧策を提案できるかを試した。両社によると概念実証は完了したが、現場への導入や状況に合わせて機器が自律的に動く仕組みはこれからだ。人の判断を助ける検証と、生産ラインが自ら計画を変えたり設備を直したりする段階は区別したい。

### Nate Grahek、画面分類でテレビ広告の自動消音を試作

<a id="radar-rundown-tv-ad-muter-prototype"></a>

- 出典：The Rundown AI
- 情報経路：Newsletter
- エビデンス区分：著者の説明
- 初出日：2026-11-26
- リンク：https://www.therundown.ai/articles/your-ai-cheat-sheet-for-thanksgiving-dinner
- 要約：The Rundownの教育担当Nate Grahekは、Macでテレビ画面を毎秒取得し、モデルに試合か広告かを判定させ、広告なら消音する個人の試作を紹介した。広告中のSNS表示や、実況をラジオ音声へ切り替える機能も試したという。「画面を見る→分類する→機器を操作する」という具体的な流れで、小さく観測可能な仕事からマルチモーダル応用を組める例だ。一方、モデル、標本数、誤検知・見逃し、端から端までの遅延、再現用の試験手順は示されない。速度・精度・費用は本人の自己報告に限られる。誤分類すれば試合まで遮ってしまうため、個人の実演を成熟製品や一般的な性能基準と同一視できない。

## 構築と運用

### Hugging Faceのサンドボックス、通信制限を適用できなければ作成を中止

<a id="radar-hf-hub-network-policy"></a>

- 出典：Hugging Face / huggingface_hub
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-11-26
- リンク：https://github.com/huggingface/huggingface_hub/releases/tag/v2.5.0
- 要約：モデルの重みを取得し、社内の推論サービスを呼ぶだけのアシスタントに、ほかのサイトへの接続も必要だろうか。huggingface_hub 2.5.0では、サンドボックスの作成時に外向きの通信をすべて止めるか、指定したアドレスやホストに限って許可できる。制限はそこで起動した全プロセスに及ぶ。指定した制限をサーバーが適用できなければ、通常の接続環境に戻す代わりに作成を中止する。利用側が選ぶ設定であり、更新しただけで全環境の通信が止まるわけではない。

### Xinference 4.3.0、会話の振り分けでキャッシュと処理中の負荷を考慮

<a id="radar-xinference-chat-routing"></a>

- 出典：Xorbits / Xinference
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-11-26
- リンク：https://github.com/xorbitsai/inference/releases/tag/v4.3.0
- 要約：会話の次の発言をどのマシンに渡すか。前の文脈がキャッシュに残っていれば再計算を省けるが、そのマシンには依頼が集中しているかもしれない。Xinference 4.3.0はセッション識別子付きの会話で、保持済みの入力の先頭部分、処理中の依頼、予約済みの容量を見て振り分ける。対話用には優先度を指定し、条件を満たす中で負荷の軽いレプリカを優先することもできる。対応するvLLMのテンソル並列レプリカはNIXLでGPU間のキャッシュ転送もできる。行き先の選択とデータの移動は別のコストで、効果は待ち時間と入力の重複度合いに左右される。

### Clay、GTMエージェントをツールループからサンドボックス型コーディングエージェントへ再設計

<a id="radar-clay-production-gtm-agents"></a>

- 出典：Latent Space
- 情報経路：ブログ、ポッドキャスト、Newsletter
- エビデンス区分：著者の説明
- 初出日：2026-11-26
- リンク：https://latent.space/p/how-clay-builds-gtm-agents-jeff-barg-head-of-ai/
- 要約：Clayの本番運用では、Sculptorを制約の多いツールループからPiベースのコーディングエージェントへ作り直し、クラウドサンドボックスでClay CLIを実行し、AudiencesでCRMとGongのデータを統合する。ジョブはBullMQ、観測はLangSmithを使い、数万行の表が生む推論スパイクにはスロットリング、停止・再開、テナント間の公平制御で対応する。自社エージェントとClaude Codeなど外部ハーネスを同等に使える設計を目指し、利用比率もほぼ半々だという。ただし全て責任者の説明であり、失敗コマンドの反復や長いトレースの自己診断は未解決で、スキルの多くは手書きのままである。

### LMCache解説、独立KVキャッシュデーモンと非プレフィックス再利用を整理

<a id="radar-lmcache-production-kv-cache-tutorial"></a>

- 出典：Daily Dose of Data Science
- 情報経路：ブログ、Newsletter
- エビデンス区分：著者の説明
- 初出日：2026-11-26
- リンク：https://blog.dailydoseofds.com/p/rethinking-kv-caching-for-production-e3a
- 要約：Daily Doseの新しい解説は、既存LMCacheのキャッシュ分離を扱う。独立デーモンがKVの寿命を管理し、CPU、ディスク、リモートバックエンドへ退避して要求・セッション・エンジン間で再利用するため、推論エンジンの再起動で全キャッシュが失われる構成を避けられる。通常の接頭辞再利用は先行文脈の一致に依存し、文書の順序や組み合わせが変われば、別々に計算したKVをそのまま連結できない。CacheBlendは一部tokenを再計算して文書間の依存を補う。READMEで確認できる設計だが、独立プロセスでも転送や保存の負荷は残り、常時hitや同一品質を保証しない。導入効果はモデル単価だけでなく、hit率、I/O、端から端までの遅延で確かめる必要がある。

<!-- radar-visual:prefix-reuse-scope -->
[![同じシステム指示・文書の接頭辞と変わる質問を、再利用KVと新規計算に分けた解説図](<https://substack-post-media.s3.amazonaws.com/public/images/9b4b874e-c487-4872-a9df-eb59252341ba_1200x900.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/9b4b874e-c487-4872-a9df-eb59252341ba_1200x900.png>)

*橙は繰り返す接頭辞、青は毎回変わる質問です。再利用にはモデル設定、先行文脈、位置の一致が必要です。図中の文書KVが「毎回同じ」という表現を、文書の並べ替えや任意の結合へ一般化できません。CacheBlendは文書間の依存を一部再計算で補います。 画像出典：[Daily Dose of Data Science / Avi Chawla](https://blog.dailydoseofds.com/p/rethinking-kv-caching-for-production-e3a)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:prefix-reuse-scope -->

### llama.cpp、AMD向けベンチマーク画面を公開しビルド履歴と生データを可視化

<a id="radar-llamacpp-amd-benchmark-dashboard"></a>

- 出典：ggml-org
- 情報経路：ブログ、公式
- エビデンス区分：著者の説明
- 初出日：2026-11-26
- リンク：https://huggingface.co/blog/ggml-org/llamacpp-amd-bench
- 要約：ggml-orgはAMD上のローカル推論を追跡するllama.cppダッシュボードを公開し、ハードウェア、モデル、ビルド、量子化形式を切り替えて比較できるようにした。現時点の対象はRadeon 8060SとRadeon AI Pro R9700S。PP512は512入力トークンの処理、TG128は既存コンテキストなしで128トークンを生成する速度を測り、コンテキスト増加時の生成スループットも表示する。週次ワークフローはllama-benchを使い、Flash Attentionの有無を各構成10回反復し、JSONLの生データも公開する。同一条件で回帰や推移を見る用途には有効だが、ゼロ文脈のtoken処理速度を実アプリの遅延へそのまま外挿できず、利用する端末と長い文脈での実測が必要だ。

## 能力とエビデンス

### NVIDIA、Nemotron Parseに公開データ、適応レシピ、DFlash2を追加

<a id="radar-nemotron-parse-open-data-finetuning"></a>

- 出典：NVIDIA
- 情報経路：ブログ、公式
- エビデンス区分：著者の研究
- 初出日：2026-11-26
- リンク：https://huggingface.co/blog/nvidia/building-on-nemotron-35-parse-open-data-fine-tunin
- 要約：NVIDIAはNemotron 3.5 Parse向けに、約998万件の合成チャート、100万件の表、790万件の多言語OCRデータを公開し、ペアデータ生成、SFT、GRPOまでの適応手順を示した。SFTでページ構造の読解能力を学習し、検証可能な報酬でテキスト、座標、表、チャート事実、完了性を評価する。推論ではDFlash2の小型ドラフトが最大32トークン先を提案し、単一H200・BF16の所定条件で並列数に応じた加速を示す。二重・三重パスは難しい領域を再クロップしてParseBenchを改善する一方、追加の要求・計算が必要になり、処理速度とのトレードオフとなる。数値は作者の測定条件に限られ、全文書、全ハードウェア、全並列度に共通する速度・精度を意味しない。

<!-- radar-visual:parse-multipass-tradeoff -->
[![全ページ一回、領域crop再読、独立領域検出器も使う三段階の文書解析を比較する図](<https://huggingface.co/datasets/nvidia/Nemotron-Parse-Blog-Assets/resolve/main/images/figure-05-multipass.png>)](<https://huggingface.co/datasets/nvidia/Nemotron-Parse-Blog-Assets/resolve/main/images/figure-05-multipass.png>)

*上から、一回でページ構造を出す経路、parserが見つけた表や図を再読する経路、追加detectorの領域も合わせて再読・統合する経路です。細部や見落としの回復を狙いますが、リクエストと計算は増えます。三段階ほど常に速いという図ではありません。 画像出典：[NVIDIA / Nemotron Parse team](https://huggingface.co/blog/nvidia/building-on-nemotron-35-parse-open-data-fine-tunin)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:parse-multipass-tradeoff -->

### ModernELECTRA、境界ウィンドウ再構成で小型エンコーダの分類と埋め込みを両立

<a id="radar-modernelectra-boundary-window-reconstruction"></a>

- 出典：Knowledgator
- 情報経路：ブログ
- エビデンス区分：著者の研究
- 初出日：2026-11-26
- リンク：https://huggingface.co/blog/knowledgator/modernelectra
- 要約：ModernELECTRAはELECTRAの置換トークン検出を維持し、境界ウィンドウ再構成を追加する。各対象トークンを含む3〜12トークンの窓を取り、左右端の隠れ状態だけを補間して元トークンを予測し、最終層に近傍情報を残す。31M英語モデルと61M・46言語モデルはいずれも約1兆トークンで学習し、最大長は8192。作者は31MモデルのGLUE 86.0を報告するが、埋め込み評価は100万件のMS MARCO三つ組で追加微調整した後の結果で、配布チェックポイントをそのまま使った性能ではない。GLUEとXTREMEは単一seedの一回実行で、同じ1兆トークン規模で窓タスクを外した対照実験もないため、新目的だけが改善要因だとは確定できない。

<!-- radar-visual:electra-boundary-window -->
[![窓の両端の隠れ状態を重み付きで混ぜ、置換語ateではなく元のcookedを予測する動画](<https://cdn-uploads.huggingface.co/production/uploads/6405f62ba577649430be5124/0li1bf6RMNdKS6nslW9mb.gif>)](<https://cdn-uploads.huggingface.co/production/uploads/6405f62ba577649430be5124/0li1bf6RMNdKS6nslW9mb.gif>)

*目標語を含む窓を取り、その両端の状態を目標までの距離で重み付けして混ぜ、入力のateではなく元のcookedを復元します。目標語自身の状態を再構成の入力には使いません。近傍情報を残すための補助学習で、未調整checkpointが完成済み検索embeddingモデルという意味ではありません。 画像出典：[Knowledgator / ModernELECTRA](https://huggingface.co/blog/knowledgator/modernelectra)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:electra-boundary-window -->

## 産業とガバナンス

### 能力向上と雇用移行の間にある、導入・転職・人材育成

<a id="radar-lukefan-employment-transition-opinion"></a>

- 出典：Luke Fan / 老范讲故事
- 情報経路：ブログ
- エビデンス区分：見解・推論
- 初出日：2026-11-27
- リンク：https://lukefan.com/2026/11/27/ai-permanent-unemployment/
- 要約：老范の新しい論考は過去のAIリスクに関する対談を振り返り、「2027年末に永久失業」という語られ方が、専門家水準へ達する能力の予測と、仕事が実際に置き換わる時期を混同していると論じる。焦点は移行の過程だ。新しい職が生まれても、失職した本人がすぐ移れるとは限らない。初級作業をすべてモデルへ任せれば、新人は複雑な成果を点検する判断力をどこで学ぶのか。手織工や電話交換手の例を使い、再訓練、導入速度、責任の分配を見るべきだと主張する。旧対談と歴史を材料にした見解であり、新しい雇用統計でも、特定年の大規模な永久失業を確認するものでもない。
