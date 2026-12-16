---
title: "AIレーダー日報：2026-11-19"
date: 2026-11-19
category: radar
cadence: daily
radarFormat: 2
lang: ja
draft: false
tags: []
description: "Anthropicの公開価格、Azureの供給契約、Gemini 4 Neonのキャッシュ料金。"
coverImage: /images/radar/daily-ai-radar-2026-11-19.ja-infographic.webp
---

補遺｜対象期間は日本時間の2026年11月18日12時から19日12時まで。深掘りは当日の新規ニュースと区別した。

## 今日の重要な変化

- [Anthropicが1株83ドルに決定。既存株主の売り出し分は会社に入らない](#radar-anthropic-ipo-price)
- [Azure向けチップのパッケージとCPU供給枠は別の契約項目](#radar-azure-intel-packaging)
- [Gemini 4 Neonの95％引きはキャッシュ済み入力が対象](#radar-gemini-neon-pricing)

## 産業とガバナンス

### Anthropic、1株83ドルでIPO価格を決定。当初の公募・売り出しは計9億8,000万株

<a id="radar-anthropic-ipo-price"></a>

- 出典：Anthropic
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-18
- リンク：https://www.anthropic.com/news/anthropic-prices-initial-public-offering
- 要約：AnthropicはA種普通株の公開価格を1株83ドルに決めた。当初の9億8,000万株のうち、約9億5,635万株が会社による発行で、残る約2,365万株は既存株主の売り出しだ。後者の代金は会社に入らない。引受会社にはさらに最大1億4,700万株を買い取る権利がある。米国時間11月19日にナスダックでANTとして取引を始める予定で、この時点では受け渡しに条件が残る。

### Microsoft、Azure向け自社チップにIntelのパッケージ技術を採用へ

<a id="radar-azure-intel-packaging"></a>

- 出典：Intel／Microsoft
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-18
- リンク：https://www.intel.com/content/www/us/en/newsroom/news/corporate/microsoft-azure-infrastructure-collaboration.html
- 要約：IntelとMicrosoftが公表した長期契約には二つの柱がある。Azure向け自社チップに、複数のチップをつなぐIntelの先端パッケージ技術EMIBを使うこと。もう一つは次世代サーバー向けを含むXeonの供給枠を複数年にわたって確保することだ。パッケージ技術の採用だけでは、ウエハー製造までIntelが受注したとはいえない。具体的な納入数量も示していない。

[Microsoftの発表](https://news.microsoft.com/source/2026/11/18/microsoft-and-intel-deepen-collaboration-to-deliver-differentiated-azure-infrastructure/)も参照。Microsoftの掲載日はIntelの発表と同じ11月18日だが、本文冒頭の日付は17日。本稿では両社の公表日を採用し、契約締結日は推定していない。

### テンセント、7～9月のフリーキャッシュフローは691億元の流出。計算資源の前払いが影響

<a id="radar-tencent-compute-prepayments"></a>

- 出典：腾讯控股
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-18
- リンク：https://www1.hkexnews.hk/listedco/listconews/sehk/2026/1118/2026111800448.pdf
- 要約：テンセントの第3四半期決算によると、営業活動による資金流入は純額で26億元だった。そこから設備投資の支払い651億元、メディアコンテンツ代46億元、リース負債の支払い20億元を引くと、フリーキャッシュフローはマイナス691億元となる。営業キャッシュフローにはHyモデルの改良、WorkBuddyの推論、クラウドサービスなどに使う計算資源の前払いが含まれる。同社試算ではこの前払いを除けばプラス169億元だが、実際の資金流出とは別の数字だ。

### Meta、ウェブ収集を巡る商用規約の再協議手順を公表

<a id="radar-meta-publisher-consultation"></a>

- 出典：Meta
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-18
- リンク：https://about.fb.com/news/2026/11/our-approach-to-updating-our-commercial-terms-of-service/
- 要約：ウェブクローラーに商用規約の改定案がどう適用されるかを巡り、報道各社から懸念が出たため、Metaは既に改定を保留していた。今回示したのは協議の進め方だ。出版社や業界団体の意見を聞いて案を見直し、2027年初めに報道各社や規制当局と再び協議する見込みだ。公表された日程は新たな利用許諾条件の発効を意味しない。

## 能力とエビデンス

### Gemini 4 Neon：100万トークンの文脈とキャッシュ料金の違い

<a id="radar-gemini-neon-pricing"></a>

- 出典：Google
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-18
- リンク：https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/
- 要約：Googleは11月18日にGemini 4 Neonの段階提供を開始した。開発者向けにはGemini APIの有料枠、個人向けにはGeminiアプリのGoogle AI ProとUltraが対象に含まれる。コンテキストは100万トークン。発表時の100万トークン当たりの単価は通常入力が3米ドル、キャッシュ済み入力が0.15米ドル、出力が15米ドル。95%引きは通常入力とキャッシュ済み入力の比較だ。長い資料を何度も使う場合でも、新たな質問と毎回の出力を同じ割引率で計算することはできない。

<!-- radar-visual:neon-pricing -->
[![Gemini 4 の3モデルを比較し、中央の Neon を青枠で示した表](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-4-neon__comparison-graphi.width-1200.format-webp.webp>)](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-4-neon__comparison-graphi.width-1200.format-webp.webp>)

*中央の青枠の Price 欄は100万トークン当たり入力3ドル、出力15ドルを示す。キャッシュが効く前と後の料金を並べたものではない。 画像出典：[Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:neon-pricing -->

### DaisyRose‑27B：長期タスクで事後学習、推論のコンテキストは 256K

<a id="radar-daisyrose-long-horizon"></a>

- 出典：RadixArk
- 情報経路：ブログ
- エビデンス区分：公式発表
- 初出日：2026-11-18
- リンク：https://www.radixark.com/blog/daisyrose-27b
- 要約：RadixArk は Qwen3.8‑27B を Miles で強化学習し、DaisyRose‑27B の複数精度の重みを公開した。学習セッションは要約を挟んで複数の軌跡にまたがり、最大百万トークンに達するが、モデルの本来のコンテキスト窓は 256K のまま。チームによると Terminal‑Bench 4.1 の pass@1 は基盤モデルの 5.6% から 12.0% に上がった。BF16 と FP8 のうち高い成績を採用しており、外部の独立した再検証ではない。

補足：[開発チームによるコンテキスト長と採点方法の説明](https://huggingface.co/blog/RadixArk/daisyrose-27b-pushing-the-frontier-of-post-trainin)。

### 微調整の所要時間：評価や保存の負荷は FLOPs だけでは見積もれない

<a id="radar-finetuning-duration-overheads"></a>

- 出典：Dharma-AI
- 情報経路：ブログ
- エビデンス区分：著者の研究
- 初出日：2026-11-18
- リンク：https://huggingface.co/blog/Dharma-AI/predicting-fine-tuning-time
- 要約：著者らは共有 H200 クラスターの教師あり微調整 272 件から、GPU 割り当て後から完了までの時間を予測した。待ち行列の時間は含まない。モデル規模や学習量のほか、評価頻度、チェックポイント保存などの派生特徴を使う。五分割交差検証での CatBoost の平均絶対誤差は 1.71 時間。単一の運用環境による論文予告であり、別世代の GPU、強化学習、例の少ない超長時間ジョブに数値をそのまま適用できない。

<!-- radar-visual:tuning-importance -->
[![微調整の所要時間を予測する特徴量の重要度ランキング](<https://cdn-uploads.huggingface.co/production/uploads/6a725daa5ca641a21ab61956/MHyGZSFJZ6HXmwAUCTAnF.png>)](<https://cdn-uploads.huggingface.co/production/uploads/6a725daa5ca641a21ab61956/MHyGZSFJZ6HXmwAUCTAnF.png>)

*上位二つは評価データ数と学習対象のパラメーター数。横軸は交差検証での特徴量の平均重要度で、評価が総時間の何割を占めるかは読み取れない。 画像出典：[Dharma-AI](https://huggingface.co/blog/Dharma-AI/predicting-fine-tuning-time)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:tuning-importance -->

### OpenAI の研究加速報告：投入、作業過程、成果を分けて見る

<a id="radar-research-acceleration-measures"></a>

- 出典：OpenAI
- 情報経路：公式
- エビデンス区分：著者の研究
- 初出日：2026-11-18
- リンク：https://openai.com/index/research-acceleration-jagged-frontier/
- 要約：報告はエージェント実行への投入、研究者の働き方、モデル能力の進展指標を分けて記録する。実行時間、コード変更量、実験数が増えても、研究そのものが同じ割合で加速したとは限らない。委任できる範囲もタスクごとに異なる。内部記録、モデルによる分類、調査、インタビューを組み合わせた組織の自己報告であり、無作為化比較試験でも、完全自律の再帰的改善を実現した証拠でもない。

## プロダクトと実際の導入

### IBM の時系列モデル：Flink SQL で予測をリアルタイムデータへ接続

<a id="radar-ibm-streamhouse-timeseries"></a>

- 出典：IBM Research
- 情報経路：ブログ
- エビデンス区分：公式発表
- 初出日：2026-11-18
- リンク：https://huggingface.co/blog/ibm-research/time-series-powered-streamhouse
- 要約：IBM は Confluent との統合を紹介した。時系列の予測や異常検知を Flink の組み込み関数から呼び出し、クラウドまたはオンプレミスで実行でき、モデルは CPU で動く。予測を操作に変えるには在庫情報、業務ルール、人の判断などを組み合わせる必要がある。製造・小売などのフローは説明用の事例で、一部の図はシミュレーションデータと明記されている。実顧客が既に得た利益や自動判断の実績とは区別したい。

<!-- radar-visual:streamhouse-time -->
[![決済イベントをストリーム予測とバッチ処理で判定する二つの経路](<https://cdn-uploads.huggingface.co/production/uploads/64e8143f6de557454220921e/Rcda03VYTPUiq9sh5zW1B.webp>)](<https://cdn-uploads.huggingface.co/production/uploads/64e8143f6de557454220921e/Rcda03VYTPUiq9sh5zW1B.webp>)

*上の青い経路では決済と最新の顧客履歴を結合し、Flink と Granite で予測する。下の灰色の経路ではデータの複製、特徴量の作成、バッチ実行を待つため、図の時間差は待ちが生じる箇所を示す例であり、性能保証ではない。 画像出典：[IBM Research / Confluent](https://huggingface.co/blog/ibm-research/time-series-powered-streamhouse)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:streamhouse-time -->

### 住友生命：経営層が先に使い、提案業務への活用を広げる

<a id="radar-sumitomo-adoption-workflow"></a>

- 出典：OpenAI／住友生命
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-18
- リンク：https://openai.com/business/customer-stories/sumitomo-life/
- 要約：事例は ChatGPT Enterprise への移行と、調査、分析コードの下書き、経営層向け提案への活用を紹介する。企画チームは一次情報も合わせて判断する。ROI は従業員の自己申告による時間節約からの推計であり、高頻度ユーザーの結果を全社員に一般化できず、監査済みの利益増加でもない。引受査定や保険金支払いなどの専門業務は今後の検討で、全面導入済みとはしていない。

### 低メモリ Android 向け Gemini：アプリの対応拡大であり、新しい端末内モデルではない

<a id="radar-gemini-lower-memory-android"></a>

- 出典：Google
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-18
- リンク：https://blog.google/innovation-and-ai/products/gemini-app/gemini-lower-memory-devices/
- 要約：Google は対象の Android Go 端末で Gemini アプリを利用可能にし、Gemini Live、カメラでの対話、画像生成を紹介した。発表は低メモリ端末に対応するアプリ構成の変更を説明しており、新しい小型モデルが端末でオフライン実行されるとは述べていない。端末や機能の利用条件は実際の対応範囲を確認する必要がある。

## 構築と運用

### SageMaker、既存の推論エンドポイント間でリージョンを越えて振り分け

<a id="radar-sagemaker-regional-routing"></a>

- 出典：AWS
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-18
- リンク：https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-cross-region-routing/
- 要約：AWSはSageMaker AIでリージョン間の推論ルーティングを開始した。既に配置したエンドポイントをルーターに登録すると、通常は同一リージョンを優先し、エラーが増えると新規リクエストを別の正常な宛先に回す。復旧すれば段階的に戻る。他地域からの流入には上限を設けられる。予備の計算能力まで自動で確保する機能ではない。経路制御の追加料金はないが、推論や監視には通常料金がかかる。

### Codex サンドボックス：開発機を作り直さず、既存環境のコマンドを制限

<a id="radar-codex-sandbox-boundaries"></a>

- 出典：OpenAI
- 情報経路：公式
- エビデンス区分：著者の説明
- 初出日：2026-11-18
- リンク：https://openai.com/index/inside-the-codex-sandbox/
- 要約：公式解説では OS ごとの機構を使い、元の開発環境で動くコマンドを制限する。典型的な workspace 設定は作業領域への書き込みを許しつつ、特定の設定ディレクトリを保護し、ネットワークを既定で制限する。読み取り範囲は作業領域より広い場合がある。コンテナーで全環境を隔離する方式ではなく、すべてのコネクターやホスト側プログラムが同じ制約を受けるわけでもない。実際の境界は権限設定とツールの実行経路で決まる。

### LangSmith：費用を PR に帰属させ、調査やレビューは別途記録

<a id="radar-langsmith-cost-outcomes"></a>

- 出典：LangChain
- 情報経路：ブログ
- エビデンス区分：公式発表
- 初出日：2026-11-18
- リンク：https://www.langchain.com/blog/langsmith-coding-agents-roi
- 要約：LangSmith Cloud の公開ベータは、コーディングエージェントのトレース費用を関与した PR に結び付ける。一つの会話から複数の PR が生まれる場合や、一つの PR に複数の会話を使う場合も扱う。未完了、クローズ、マージを区別し、PR を作らない調査やコードレビューは未帰属費用として会話に戻って確認できる。マージされた PR 当たりの費用は分析の入口であり、純粋な投資収益率ではない。未帰属だから無駄ともいえない。

## 深掘り

### Redis Iris のデモ：古い返金状態ではなく、処理手順を再利用

<a id="radar-iris-playbook-live-state"></a>

- テーマ：構築と運用
- 出典：Daily Dose of Data Science
- 情報経路：Newsletter
- エビデンス区分：著者の説明
- 初出日：2026-11-19
- リンク：https://blog.dailydoseofds.com/p/gpu-architecture-clearly-explained
- 要約：Redis と協力したデモは、返金について一度質問した後、状態を更新し、別の言い方でもう一度尋ねる。意味ベースの回答キャッシュは古い結果にヒットした一方、Iris は処理手順を再利用して、その時点のデータを読み直した。この二往復の例は手順と答えの再利用の違いを示すが、常に再推論が不要だという証明でも、一般的な速度・精度・トークン削減の評価でもない。

### The Silent Consensus：撤回可能な権限と、人の責任を制度の議論へ

<a id="radar-silent-consensus-human-authority"></a>

- テーマ：産業とガバナンス
- 出典：OpenAI／Dean Ball
- 情報経路：ブログ
- エビデンス区分：見解・推論
- 初出日：2026-11-18
- リンク：https://openai.com/index/the-silent-consensus/
- 要約：講演を基にした論考は、個々の技術選択が合理的でも、その積み重ねが人の実質的な決定権を弱めうると論じる。著者は理解可能な権限、監査できる行動、撤回できる認可、人とエージェントの行動を結び付けた責任を提案する。冒頭は著者個人の見解であり、OpenAI 全体の立場とは限らないと明示する。新しい法律、実装済み機能、実験結果ではなく制度上の主張である。

### AI 評価の三つの溝：データ理解、要件の明示、汎化の検証

<a id="radar-evals-three-gulfs"></a>

- テーマ：構築と運用
- 出典：ByteByteGo／Hamel Husain、Shreya Shankar
- 情報経路：Newsletter
- エビデンス区分：著者の説明
- 初出日：2026-11-18
- リンク：https://blog.bytebytego.com/p/evals-for-ai-engineers
- 要約：書籍の抜粋は、実際の入力を理解し、目標を明確な要件にし、新しい例でもモデルが要件を満たせるかを確かめるという「三つの溝」で開発を整理する。メール要約の失敗は、要求の曖昧さや入力の見落としにも起因し、すべてをモデル能力の問題にはできない。新しい自動採点器ではなく評価方法の解説。冒頭の広告と書籍の本文は分けて読む必要がある。

### CodeRabbit インタビュー：PR 数だけでなく、計画とリリース結果を検証

<a id="radar-software-factory-review-layers"></a>

- テーマ：構築と運用
- 出典：The Pragmatic Engineer／Gergely Orosz
- 情報経路：Newsletter、ポッドキャスト
- エビデンス区分：見解・推論
- 初出日：2026-11-18
- リンク：https://newsletter.pragmaticengineer.com/p/software-factories-and-code-reviews
- 要約：Harjot Gill は CodeRabbit で、エージェントの出力を形式手法、決定論的シミュレーション、開発環境、段階的リリースなどのフィードバックに接続し、人は計画や最終成果をより多く審査すると説明する。一方、司会者は新しい AI 製品で事業を拡張する開発ツール企業と、予算や需要が固定された企業を区別する。PR 数や支出は生産性の共通尺度ではなく、人の責任をなくす理由でもない。
