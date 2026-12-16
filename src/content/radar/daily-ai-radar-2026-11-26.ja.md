---
title: "AIレーダー日報：2026-11-26"
date: 2026-11-26
category: radar
cadence: daily
radarFormat: 2
lang: ja
draft: false
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-26.ja-infographic.webp
---


対象期間：2026-11-25 12:00から2026-11-26 12:00まで（日本時間、開始を含まず終了を含む）。末尾の画像モデルカードは確認日を記した深掘りで、本号の新規公開には含めません。

## 今日の重要な変化

- [SpaceXの軌道上データセンター、条件付き許可でも残る課題](#radar-fcc-orbital-data-center)
- [ChatとWorkの共通枠に含まれないInstantの扱い](#radar-chat-work-shared-meter)
- [コード生成から本番挙動の検証へ：Rust移行ではモデル呼び出し前後を照合](#radar-anthropic-rust-verification-loops)

## 産業とガバナンス

### 米FCC、SpaceXの軌道上データセンター計画を一部条件付きで許可

<a id="radar-fcc-orbital-data-center"></a>

- 出典：FCC Space Bureau
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-25
- リンク：https://docs.fcc.gov/public/attachments/DA-26-1273A1.txt
- 要約：米連邦通信委員会の宇宙局は11月25日、Starmindの申請を一部条件付きで認め、残りの判断は保留した。計画の規模は最大100万機の衛星を使う軌道上のデータセンター網だ。これはすでに軌道上で稼働している機数でも、販売できるAI計算能力でもない。たとえば高度600キロを超える軌道で運用する衛星を配備する前に、SpaceXは宇宙ごみの低減に関する最終計画を含む変更申請を提出する必要がある。規制面の手続きは進んだが、利用者が提供時期や費用を比較できる段階とは異なる。

### 17人の科学者、研究Agentへの信頼を5つの次元に分解

<a id="radar-ai2-scientist-agent-boundaries"></a>

- 出典：Ai2
- 情報経路：ブログ、公式
- エビデンス区分：著者の研究
- 初出日：2026-11-25
- リンク：https://huggingface.co/blog/allenai/where-scientists-draw-the-line-on-ai-agents
- 要約：Ai2は米国の自然科学・応用科学・社会科学の研究者17人にインタビューし、科学Agentへの信頼を検証可能性、プライバシー、客観性、説明責任、透明性の5次元に整理しました。参加者はデータ処理や定型コードの自動化に期待する一方、相反する文献の見落とし、権限外ファイルへのアクセス、手法の再現性、AIの寄与の開示を確認したいと述べています。AIと自身の文章上の貢献を区別できず、論文全体を書き直した例もありました。研究者がbenchmark設計へ参加し、タスク完遂だけでなく研究規範への適合も測る案を提示します。ただし17人の探索的質的研究で、代表調査でも特定Agentの実証評価でもありません。

## プロダクトと実際の導入

### OpenAIがChatとWorkの共通利用枠を説明。Instantは枠を消費せず

<a id="radar-chat-work-shared-meter"></a>

- 出典：TechCrunch / Jagmeet Singh
- 情報経路：報道
- エビデンス区分：取材調査
- 初出日：2026-11-25
- リンク：https://techcrunch.com/2026/11/25/openai-says-heavy-chatgpt-users-may-hit-limits-sooner-as-it-merges-chat-and-work/
- 要約：11月25日にTechCrunchが伝えたOpenAI広報の説明によると、ChatGPTのChatとWorkを統合すると、両方の利用が一つの枠に計上される。Instantでの会話はこの枠を消費せず、上限に達した後も使える。大半の人への影響は小さいと同社は見込む一方、利用量の特に多い一部の人は以前より早く上限に達する可能性がある。新しい画面の展開は少数のPro契約者から始まった段階で、全契約者の移行が済んだわけではなく、作業ごとの一律の利用回数も読み取れない。

### Everyが1,750万ドル調達、メディア・ソフトウェア・研修の一体化へ

<a id="radar-every-series-a-ai-native-company"></a>

- 出典：Every
- 情報経路：ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-25
- リンク：https://every.to/on-every/we-raised-17-5-million-to-make-you-and-your-team-ai-native
- 要約：EveryはIA Ventures主導で1,750万ドルのシリーズAを調達し、ポストマネー評価額は1億1,000万ドルだと発表しました。資金は文章、ソフトウェア、スキル、チーム研修を束ねた購読サービスの拡充に使うとしています。同社の主張は、汎用モデルの能力はいずれ誰もが使える「床」になり、差は現実の課題を選び、仕事の流れを設計し、結果に責任を持つ側から生まれるというものです。35人のメディア兼テクノロジー企業で、1人が2020年の3人、5人、10人分の仕事をしているとも述べます。調達額と評価額は当事者発表であり、生産性倍率は創業者の自己申告です。対照実験や第三者監査がなく、一般的な生産性指標にはできません。

## 構築と運用

### TRL 1.19.0、学習例ごとに教師モデルを指定可能に

<a id="radar-trl-multi-teacher"></a>

- 出典：Hugging Face / TRL
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-11-25
- リンク：https://github.com/huggingface/trl/releases/tag/v1.19.0
- 要約：数学とプログラミングを扱う小型モデルを育てるとき、すべての解答を一つの大規模モデルに採点させる必要はない。TRLの蒸留用トレーナーは複数の教師を登録でき、各学習例のteacher_idで出力を評価するモデルを選べる。数学には数学用、コードにはコード用の教師を使う仕組みで、全教師の点数を平均するわけではない。エージェントの蒸留では操作によって状態が変わる環境にも接続できる。学習例をどの教師に割り振るか、別の課題でも効果があるかの検証は学習側に残る。

### Anthropic、シャドートラフィックと3層の検証ループで中核APIを移行

<a id="radar-anthropic-rust-verification-loops"></a>

- 出典：The Pragmatic Engineer / Anthropic
- 情報経路：Newsletter、公式
- エビデンス区分：公式発表
- 初出日：2026-11-25
- リンク：https://newsletter.pragmaticengineer.com/p/how-anthropic-builds-software-in
- 要約：Anthropicは、変化し続けるMessages APIをPythonからRustへ移行しました。難所はコード生成ではなく、新旧の挙動が同等だと証明することでした。モデル呼び出しは一度だけ行い、同じ出力をRust側へ再生。リクエスト本文を保存せず、チェックポイントと差分の「指紋」で不一致を分類しました。Agentがサンドボックスで再現・修正し、本番シャドートラフィックで外側の検証を行い、レビュー結果をメモリーループへ反映します。高リスク変更には人間の判断を残しています。CPU約70%減、最初のトークンまでの中央値約20%減は同社の本番指標で、独立ベンチマークではありません。

<!-- radar-visual:rust-shadow-replay -->
[![PythonとRustで解析・検証・プロンプト構築・出力処理を比較し、モデル出力を一度だけ生成して再生する図](<https://substack-post-media.s3.amazonaws.com/public/images/e18955d2-25dd-431b-a5b9-55727dc8789f_1374x860.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/e18955d2-25dd-431b-a5b9-55727dc8789f_1374x860.png>)

*上段の分岐と破線に注目すると、モデルを呼ぶのはPython側の一度だけで、その出力をRustへ再生し、生成の揺らぎを比較から除きます。下段は最初の差分位置、処理段階、長さを記録する例で、顧客のリクエスト本文を診断ログへ残すものではありません。数値は仕組みを示す例です。 画像出典：[Anthropic / The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/how-anthropic-builds-software-in)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:rust-shadow-replay -->

### CUGAは音声をテキストAgentの外側に分離、核心は言語横断検索

<a id="radar-ibm-cuga-indic-voice-agent"></a>

- 出典：IBM Research
- 情報経路：ブログ、公式、GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-11-25
- リンク：https://huggingface.co/blog/ibm-research/an-indic-voice-agent-with-cuga
- 要約：IBM Researchはインド諸語向けの農業音声Agentを紹介しました。音声認識と合成はテキスト入出力の中核を挟む薄い層で、本当の落とし穴はヒンディー語の質問から英語の手引きを検索する処理です。英語専用埋め込みでも5件は返りますが、すべて誤った箇所になり得ます。multilingual-e5-largeへ替えることで、異なる言語を共通の意味空間へ写し、1つの英語資料を多言語で利用し、出典ページも示します。読み上げに不向きなMarkdownを除去し、安価な事前チェックで話題外入力も弾きます。現時点ではHugging Face Spaces上のプロトタイプで、Bharat Coreとの組み合わせは拡張案です。既存Demoの企業向けセキュリティ、プライバシー、法令準拠を保証するものではありません。

### 個人ソフトの鍵は大量生成ではなく、理解し試せる制御面を残すこと

<a id="radar-thariq-human-folder-decision-models"></a>

- 出典：Latent Space
- 情報経路：ポッドキャスト
- エビデンス区分：見解・推論
- 初出日：2026-11-25
- リンク：https://latent.space/p/the_revolution_vs_the_renaissance_thariq_shihipar_openai/
- 要約：Thariq Shihiparは、Agentによるコーディングでも人間の制御感を残す2つの方法を語りました。ゲームではコメント密度を高くし、1文字変数を禁じるなどの規則を/humanディレクトリへ置き、仕様のように読めるファイルを実際に動くコードとして編集します。モデルに基礎部品を作らせ、人が遊びながら調整する設計です。もう1つはdecision modelで、固定ロジックと完全なツールループの中間として、設計者が定めた行動から1回の前向き計算で経路を選び、必要な場合だけ推論やツール利用へ移します。ただし自信を持って誤る可能性や、速度・費用・能力の交換条件があります。作ったMac Dockを使わなくなった経験から、本当の課題はモード切替ではなく、SNSを見ている瞬間の把握だと分かったとも述べました。

## 能力とエビデンス

### 16の方策最適化手法、差は基準・スケーリング・クリッピング・信用割当にある

<a id="radar-policy-optimization-methods-map"></a>

- 出典：Daily Dose of Data Science
- 情報経路：Newsletter
- エビデンス区分：著者の説明
- 初出日：2026-11-26
- リンク：https://blog.dailydoseofds.com/p/16-policy-optimization-methods-for-8e6
- 要約：この解説はREINFORCE、PPO、RLOO、GRPO、DAPO、GSPO、CISPO、SAPO、VAPO、VinePPOなどを、報酬を何と比較するか、Advantageをどうスケーリングするか、どこで更新をクリップするか、長い軌跡へどう信用を割り当てるか、という共通軸で整理します。criticを外しても必ず安くなるわけではなく、複数回答や継続サンプルの生成コストが増えます。グループ内の報酬がすべて同じなら相対比較から学ぶ信号もありません。著者は軌跡、報酬、確率比、検証器の抜けを先に調べ、サンプリングと更新の総コストを数えるよう促しています。統一条件の性能ランキングではなく、教育的な整理です。

<!-- radar-visual:policy-gmpo-aggregation -->
[![GMPOが複数tokenの確率比を幾何平均で集約して目的関数へつなぐ解説図](<https://substack-post-media.s3.amazonaws.com/public/images/08c5278d-9e86-4053-9301-7760faf00e4a_2528x1696.jpeg>)](<https://substack-post-media.s3.amazonaws.com/public/images/08c5278d-9e86-4053-9301-7760faf00e4a_2528x1696.jpeg>)

*総説のGMPOに絞った図です。左のtoken確率比を幾何平均で集約し、極端な比の影響を抑える目的関数へつなぎます。集約方法の説明であり、16手法の実測順位でも、訓練総費用の削減を示す証拠でもありません。 画像出典：[Daily Dose of Data Science / Avi Chawla](https://blog.dailydoseofds.com/p/16-policy-optimization-methods-for-8e6)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:policy-gmpo-aggregation -->

### Inkling 2 Miniの著者試用：速度の体感と実際の選定を分けて考える

<a id="radar-luke-inkling-mini-local-test"></a>

- 出典：Luke Fan
- 情報経路：ブログ
- エビデンス区分：著者の実測
- 初出日：2026-11-26
- リンク：https://lukefan.com/2026/11/26/mira-inkling-2-mini-qwen-local-ai/
- 要約：Luke Fanは32GBのM2 Maxで264億パラメータのInkling 2 Miniを動かし、同程度のQwen 3.8 27Bより速いと体感しました。ただし統一した計時や標準benchmarkは示していません。記事は、公開版が中間12層を固定で3回循環し、重みを増やさず計算を増やす仕組みだと説明します。課題に応じて反復回数を変えられる研究版とは異なります。著者はオフラインのコード修正や選択肢からの判断ならInklingを試し、長文や自然な顧客対応ではQwenを選ぶとしています。どちらもファンが回り続け、電池と消費電力が現実のコストです。単発の主観評価で全面的な優劣を決めず、自分の資料、ネット接続、端末条件で再検証する必要があります。

<!-- radar-visual:inkling-weight-reuse -->
[![前後各6層と中間12層を3回使い、24層の重みで48回の層処理を行うInkling Miniの模式図](<https://pictures.lukefan.com/mira-inkling-2-mini-qwen-local-ai/mira-inkling-2-mini-qwen-local-ai-02.jpg>)](<https://pictures.lukefan.com/mira-inkling-2-mini-qwen-local-ai/mira-inkling-2-mini-qwen-local-ai-02.jpg>)

*中央の循環は12層を3回通る意味です。前後各6層を加えると保存する重みは24層分、tokenあたりの層処理は48回になります。図中の中国語「存」は保存、「算」は計算を指します。原文の仕組みの模式図で、端末速度やメモリ使用ピークの測定ではありません。 画像出典：[Luke Fan（原文机制示意 / 原文の仕組みの模式図）](https://lukefan.com/2026/11/26/mira-inkling-2-mini-qwen-local-ai/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:inkling-weight-reuse -->

### Scott Aaronson、AI数学証明の衝撃を記す一方で暗号の噂に線引き

<a id="radar-scott-math-claims-rumor-boundary"></a>

- 出典：Shtetl-Optimized (Scott Aaronson)
- 情報経路：ブログ
- エビデンス区分：見解・推論
- 初出日：2026-11-25
- リンク：https://scottaaronson.blog/?p=10379
- 要約：Scott Aaronsonは個人ブログで、AI研究所が数学・計算量理論の証明資料を相次いで公開する状況への衝撃を記しました。Lean証明書を伴う資料に高い信頼を置き、新しい大陸が見えてくるような変化だと表現します。ただし、これは進展に対する専門家の判断で、すべての証明を対象とした独立検証報告ではありません。暗号の話はさらに分けています。研究所に何らかの重大なアルゴリズム上の成果があると考える一方、詳細を見るか研究所から直接聞くまでは具体的内容に自信がなく、未確認の噂を広めたくないと明言し、ECDSAが破られたかにも答えていません。公開論文、形式証明書、専門家の評価、非公開の噂を区別し、著者の高揚から「暗号が崩壊した」と結論しないことが重要です。

## 深掘り

### NVIDIA視覚モデルカードを読む：画像生成器と全体の道具立ては別

<a id="radar-nvidia-nemotron-model-card-observation"></a>

- テーマ：能力とエビデンス
- 出典：NVIDIA
- 情報経路：公式
- エビデンス区分：プロジェクト説明
- 初出日：未確認
- 確認日：2026-11-26
- リンク：https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B
- 要約：NVIDIAのPixel as Codeは、異なる表現を「生成→レンダリング→検査」という共通の流れへ接続します。視覚tokenはラスタ画像を生成し、SVGやHTML/CSSなどの明示的プログラムは編集可能な構造を残します。現行モデルカードで提供されるNemotron-Labs-Image-30B-A3Bは画像生成部品で、視覚tokenizer、モデル定義、推論コードが付属します。一方、VisualCreation harness全体とVisionCodeは法的審査後の公開待ちです。基盤全体の実演・指標を、単一モデルのダウンロードで再現できる能力と混同できません。推論の参考例はH100 80GBを4枚使用し、ライセンスは非商用の研究・評価に限定されています。初公開日は未確認で、本項は現在の公開モデルカードの観察であり、今日の新公開とは扱いません。

<!-- radar-visual:pixel-as-code-two-routes -->
[![視覚tokenから画素への復号と、明示プログラムから編集可能作品へのレンダリングを並べた図](<https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B/resolve/main/assets/pixel-as-code-overview.png>)](<https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B/resolve/main/assets/pixel-as-code-overview.png>)

*左は視覚tokenを画素へ復号し、右はSVG・HTML・LaTeXなどのプログラムをレンダリングして編集可能な作品へ変えます。下段は両方を生成・描画・検査という共通インターフェースへ接続します。枠組みの考え方と例であり、右の作品から現行画像モデルの配布物に全編集ツールが含まれるとは判断できません。 画像出典：[NVIDIA / Nemotron-Labs-VisualCreation](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:pixel-as-code-two-routes -->
