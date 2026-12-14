---
title: "AIレーダー日報：2026-12-09"
date: 2026-12-09
category: radar
cadence: daily
radarFormat: 2
lang: ja
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-09.ja.mp3
audioDuration: 1325
audioSize: 10600533
audioNotice: 本号の音声は、確定した日本語原稿をもとにNotebookLMで生成しました。
coverImage: /images/radar/daily-ai-radar-2026-12-09.ja-infographic.webp
plainSummary: "EUがAWSとAzureを対象に、クラウド初のゲートキーパーを指定した。米国のサーバー対中迂回輸出事件では被告が1人加わった。Googleは部分編集とレイヤー分けができるNano Banana 3を発表した。"
tags: []
---

対象期間：2026-12-08 12:00から2026-12-09 12:00まで（日本時間、開始を含まず終了を含む）。

## 今日の重要な変化

- [EUがクラウドで初のゲートキーパーを指定。AmazonとMicrosoftは、AWSとAzureを6カ月以内に適用義務に対応させる必要がある。](#radar-dma-cloud)
- [サーバーの中国向け迂回輸出をめぐり、米検察が追起訴状を公開。新たな被告は1人で、有罪が確定したわけではない。NVIDIAは被告ではない。](#radar-megaspeed-indictment)
- [Nano Banana 3の提供が始まった。画像の中から変更したい対象を選んだり、平面画像を個別に編集できるレイヤーに分けたりできる。](#radar-nano-banana-3)

## 産業とガバナンス

### EUがクラウド初のゲートキーパーを指定、AWSとAzureの対応期限は6カ月

<a id="radar-dma-cloud"></a>

- 出典：European Commission
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-08
- リンク：https://digital-strategy.ec.europa.eu/en/news/commission-designates-amazons-and-microsofts-cloud-services-under-digital-markets-act
- 要約：欧州委員会はデジタル市場法（DMA）に基づき、クラウド分野で初めてAmazonとMicrosoftをゲートキーパーに正式指定した。対象サービスはそれぞれAWSとAzure。今年6月に示された暫定見解を正式決定に進めたもので、両社には適用される義務を果たすまで6カ月の猶予がある。欧州委は独自技術が他社クラウドへの切り替えを難しくしていると指摘した。調達・運用担当者にとって注目点は今後の具体的な対応で、指定によって料金が下がったり、移行が容易になったりしたわけではない。現行のDMA上の義務がクラウド市場の競争上の問題に対応できるかを調べる別件の調査も続いている。

### 続報｜米検察、サーバーの中国向け迂回輸出事件で追起訴状を公開、被告1人を追加

<a id="radar-megaspeed-indictment"></a>

- 出典：U.S. Department of Justice / SDNY
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-08
- リンク：https://www.justice.gov/usao-sdny/pr/three-defendants-charged-superseding-indictment-conspiring-divert-us-technology-china
- 要約：米ニューヨーク南部地区の連邦検察は、NVIDIA製GPUを搭載した高性能サーバーを不正に中国へ迂回輸出するため共謀したとして、Shuwei（Sam）Shao被告を加えた追起訴状を公開した。Yih-Shyan（Wally）Liaw被告とRuei-Tsang（Steven）Chang被告は今年3月に起訴済み。検察によるとLiaw被告は公判を待っており、Chang、Shao両被告は逃亡中だ。今回は下流の流通をめぐる事件で起訴対象が広がった。NVIDIAは被告ではなく、3人には無罪推定が適用される。

### 続報｜Claudeが暗号解析への利用を制限、暗号実装の不具合調査は引き続き可能

<a id="radar-claude-cryptanalysis-policy"></a>

- 出典：Anthropic / Claude
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-08
- リンク：https://claude.com/changelog/cyber-safeguards-cryptanalysis
- 要約：AnthropicはClaudeの利用ポリシーを改定し、実際のシステムで広く使われる暗号を破る手法の開発・改良や、その安全性を支える数学問題の解決に使うことを禁止した。Opus 5.5、Fable 5.2、Mythos 5.2では対策がすでに稼働し、サイバーセキュリティ用途の利用審査を通ったユーザーにも適用する。これは提供会社の利用ルールで、アプリへの暗号化の追加や暗号実装の不具合調査は引き続き認められる。暗号に近い分野の正当な数学研究まで誤って止める可能性はあるという。

### SEMI、世界の半導体製造装置販売を2028年に2,790億ドルと予測

<a id="radar-semi-equipment-forecast"></a>

- 出典：SEMI / PR Newswire
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-09
- リンク：https://www.prnewswire.com/news-releases/global-semiconductor-equipment-sales-projected-to-reach-a-record-of-279-billion-in-2028-semi-reports-302959902.html
- 要約：業界団体SEMIはSEMICON Japanで年末見通しを発表した。装置メーカー（OEM）ベースの世界の半導体製造装置販売額は、2026年の1,820億ドルから2028年には2,790億ドルに伸びると予測する。先端DRAMと最先端ロジックへの投資が想定より強く、2026年のウエハー製造装置の見通しを年央から上方修正した。テスト装置やパッケージング装置も伸びると見込む。対象は装置メーカーの販売額で、2026年分も通年の予測であり、確定売上や半導体そのものの販売額ではない。

### Inco AIがシードで4,500万ドルを調達、推論の運用をエージェントで最適化

<a id="radar-inco-seed"></a>

- 出典：TechCrunch
- 情報経路：報道
- エビデンス区分：取材調査
- 初出日：2026-12-08
- リンク：https://techcrunch.com/2026/12/08/inco-ai-wants-to-speed-up-ai-inference-using-you-guessed-it-ai-agents/
- 要約：TechCrunchは共同創業者への取材をもとに、Inco AIがB Capital、E14、Tectonicの主導するシードラウンドで4,500万ドルを調達したと報じた。Incoは顧客の推論処理を自社で引き受ける。同社によると、投機的デコーディングなどを土台に、エージェントが実際のトラフィックからボトルネックを見つけ、GPUカーネルから推論サービスまで調整する。売るのは顧客の処理に合わせて調整した計算資源で、導入を検討するなら一社の高速化事例より、自分たちのタスクとハードウェア条件での比較が重要になる。

## プロダクトと実際の導入

### Nano Banana 3の提供開始、画像内の対象を選んで編集、レイヤー分けも可能に

<a id="radar-nano-banana-3"></a>

- 出典：Google
- 情報経路：公式、ブログ
- エビデンス区分：公式発表
- 初出日：2026-12-08
- リンク：https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
- 要約：GoogleはNano Banana 3を発表し、Geminiアプリ、Google検索、Gemini Notebookなどで世界向けに順次提供を始めた。タップや手描き、文章で対象を指定すれば、ポスターの見出しや商品の色を変えるために画像全体を作り直す必要がない。平面画像を背景・物体・文字に分けたり、背景を透過させたりもできる。隠れていた部分はモデルが生成して埋めるため、元の画像を復元するわけではない。編集できる文字や場面に合わせた効果を含むSVGはAPIかGoogle Flowから指定し、Gemini APIでは有料枠が必要。Geminiアプリは18歳以上が対象で、上限は契約によって異なる。ほかの製品も機能や利用条件がそれぞれ異なる。

<!-- radar-visual:nano-banana-3-transparent-stickers -->
[![市松模様の上に丸い印章や切手、四つ角の星など、輪郭の異なるステッカーが6枚並ぶ](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/04_-_Transparent_stickers.width-1200.format-webp.webp>)](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/04_-_Transparent_stickers.width-1200.format-webp.webp>)

*左下の切手のギザギザや下段中央の星のくぼみまで、市松模様が見えます。背景の透過を示す例で、隠れていた元の絵を復元できたかどうかは分かりません。 画像出典：[Google / Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:nano-banana-3-transparent-stickers -->

### CanvaがCoraを提供開始、一つのエージェントで複数形式の制作を進める

<a id="radar-canva-cora"></a>

- 出典：Canva
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-09
- リンク：https://www.canva.com/newsroom/news/cora-ai-creative-partner/
- 要約：Canvaは世界のFreeとProユーザーにCoraの提供を始めた。以前は作業ごとに別のエージェントが担当していたが、Coraでは一つのエージェントが同じ企画のプレゼン資料やポスターなど、形式をまたいで制作を進められる。成果物はCanvaのネイティブ形式なので、一枚の画像として固定されず、チームで文章やレイアウトを直せる。処理能力はStandard、Premium、Ultraの3段階から、作業の難しさに合わせて選ぶ仕組みだ。

### Roblox Build、条件を満たす米国のプレイヤーに順次提供

<a id="radar-roblox-build-us"></a>

- 出典：Roblox
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-08
- リンク：https://about.roblox.com/newsroom/2026/12/scaling-build-for-the-us-and-beyond
- 要約：Robloxは5カ国で試行してきたゲーム制作ツールBuildを、利用条件を満たす米国のプレイヤーに順次提供する。世界展開は2027年の予定。遊び方を伝えると、リード役が計画を立て、スクリプト、3Dシーン、UIの専門エージェントが並行して作業する。作り手は試遊や修正を経て公開できる。当初、公開されたゲームをプレイできるのは16歳以上で、Roblox KidsやSelectのアカウントへの公開には追加審査を要する。ここでの年齢条件は公開されたゲームを遊ぶ側のものだ。

### 続報｜WhatsAppの詐欺警告、限定テストから提供範囲を拡大

<a id="radar-whatsapp-scam-rollout"></a>

- 出典：Meta / WhatsApp
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-08
- リンク：https://about.fb.com/news/2026/12/introducing-scam-alert-on-whatsapp/
- 要約：WhatsAppは8月の限定テストを経て、任意で有効にできるScam Alertの提供を英語が広く使われる国から順次始めた。有効にすると、知らない相手からのメッセージが不審と判定されたときにやり取りを一時停止し、共通のグループなどの情報を表示する。利用者はブロックして通報するか、信頼できる相手として会話を続けるかを選べる。Metaによると判定は端末内で行い、個人のメッセージは引き続きエンドツーエンド暗号化で保護する。誤検知したチャットのメッセージをWhatsAppに共有し、検知の改善に役立てるかどうかも利用者が選べる。

<!-- radar-visual:whatsapp-scam-alert-payment -->
[![身元調査費として200ドルを求めるメッセージの下に、詐欺の警告と、ブロックするか会話を続けるかの選択肢が表示される](<https://about.fb.com/wp-content/uploads/2026/12/WA-Scam-Alert__Header.jpg>)](<https://about.fb.com/wp-content/uploads/2026/12/WA-Scam-Alert__Header.jpg>)

*この例では、採用担当者を名乗る相手が200ドルの前払いを求め、後で返金してさらに20ドルを還元すると約束しています。表示は「詐欺の可能性があります」にとどまり、詳しい理由を見てからブロックするか会話を続けるかを選べます。 画像出典：[Meta / WhatsApp](https://about.fb.com/news/2026/12/introducing-scam-alert-on-whatsapp/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:whatsapp-scam-alert-payment -->

## 能力とエビデンス

### Ai2がSPECTER3を公開、論文のタイトルや要旨だけでなく長い本文も検索に活用

<a id="radar-specter3"></a>

- 出典：Ai2
- 情報経路：ブログ
- エビデンス区分：著者の研究
- 初出日：2026-12-08
- リンク：https://huggingface.co/blog/allenai/specter3
- 要約：Ai2は論文と特許の検索向けに、2億7000万から40億パラメーターの埋め込みモデルSPECTER3を4種類公開した。SPECTER-Benchの学習・評価データと評価コードも公開した。単一ベクトル（dense）の3モデルは約3万2000トークンまでの論文を読めるが、late interaction版の上限は8192トークンだ。文献検索ではタスクに応じた指示をクエリ側に加えるため、文献は一度ベクトル化しておけばよい。チームの英語タスクによる評価では前世代より検索性能が上がったが、独立した追試ではない。細かな照合に向く後段相互作用（late interaction）版はトークンごとにベクトルを保存するため、索引のコストが増える。

<!-- radar-visual:specter-bench-ranking -->
[![SPECTER-Benchのランキング評価。横棒のうち明るい緑がSPECTER3のlarge、base、smallを示す](<https://www.datocms-assets.com/64837/1796702454-specter-bench-ranking-results-dec07.png>)](<https://www.datocms-assets.com/64837/1796702454-specter-bench-ranking-results-dec07.png>)

*明るい緑の棒は上から順に0.845、0.828、0.802です。54のテストセットで上位10件の並びを評価した平均スコア（nDCG@10）で、高いほど良く、検索のヒット率とは異なります。 画像出典：[Ai2 / SPECTER-Bench](https://huggingface.co/blog/allenai/specter3)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:specter-bench-ranking -->

## 構築と運用

### OpenAIがNemesIISの対応事例を公表、共通部品でも影響範囲は異なる

<a id="radar-openai-coordinated-vulnerability-response"></a>

- 出典：OpenAI
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-08
- リンク：https://openai.com/index/vulnerability-response-with-ai/
- 要約：OpenAIはSearchlight Cyberと連携したNemesIISへの対応を公表した。Windows上の.NETの問題がどの製品に及ぶかの調査にCodexを使い、チームが所有する管理下の環境で確認した。テストしたExchange ServerとSharePoint Serverは関連部品を共有していたものの、影響を受ける条件が違ったため、部品一覧だけでは修正の優先度は決められない。チームはMicrosoftに報告し、米サイバーセキュリティ・インフラ安全保障庁（CISA）にも通知した。修正パッチの開発中には暫定対策を検証した。共同対応の事例であり、すべてのバージョンや設定に同じ結果が当てはまるわけではない。

### 続報｜第三者のEarshot、スマホのブラウザーでCohere Nanoを使って文字起こし

<a id="radar-earshot"></a>

- 出典：Robert Wittams
- 情報経路：ブログ
- エビデンス区分：著者の実測
- 初出日：2026-12-08
- リンク：https://robert.wittams.com/posts/earshot/
- 要約：Robert WittamsはCohereのTranscribe 2 Nanoを約290 MBの4ビットONNXモデルに移植し、ブラウザー内で音声を処理するEarshotを作った。WebGPUでデコードを高速化し、読み込み方法を変えてWebAssemblyでのメモリー負荷を抑えた。[Simon Willisonは自身のiPhoneのSafariでリアルタイム文字起こしに成功した](https://simonwillison.net/2026/Dec/8/earshot/)。端末内で動かす選択肢が増えたのであって、Cohereがネイティブのストリーミング機能を加えたわけではない。初回のダウンロードや動作速度は端末とブラウザーの対応状況に左右される。

### 続報｜Unsloth 0.1.931-beta、Qwen4の投機的デコーディングを更新

<a id="radar-unsloth-931"></a>

- 出典：Unsloth
- 情報経路：GitHub
- エビデンス区分：著者の実測
- 初出日：2026-12-08
- リンク：https://github.com/unslothai/unsloth/releases/tag/v0.1.931-beta
- 要約：Unslothは0.1.931-betaに合わせ、新しい複数トークン予測層（MTP）を含むQwen4-35B-A3BのGGUFを再公開した。新ファイルを使い、モデル全体をNVIDIA GPUかROCm対応のAMD GPUの1枚に載せると、標準で一度に3トークンの候補を先読みする。採用するのは本体モデルで検証を通った候補だけだ。チームがRTX 5090でUD-Q4_K_XLの新旧GGUFを比べたところ、毎秒269.2トークンから298.4トークンになった。特定の構成での測定で、旧ファイルや別構成で同じ先読み数や高速化が得られるわけではない。

## 深掘り

### MiroのAngularJS移行完了まで：依存の増加を止め、消せるかを検証する

<a id="radar-miro"></a>

- テーマ：構築と運用
- 出典：Miro / Ahmed El Gabri
- 情報経路：ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-23
- リンク：https://miro.com/articles/engineering/how-miro-got-rid-of-angular-in-thirty-working-days/
- 要約：Miroのエンジニアが、7月1日から9月2日まで進めたAngularJS移行の仕上げを振り返った。まず構文木を解析して古い参照を数え、CIで参照数の増加を止めたうえで依存関係に沿って取り除いた。別のエージェント群に反例を探させると、「安全に削除できる」とした19件のうち10件が覆った。上級エンジニア1人が指揮して全変更を確認し、50人以上がPRのレビューに参加した。約30営業日というのは仕上げの期間で、数年にわたる移行全体の工期ではない。

  ほかの移行にも生かせるのは、古い経路を消す前の検証だ。Miroでは挙動が変わる箇所を機能フラグで切り替え、段階的に展開し、新経路を全ユーザーに開いたまま一定期間運用してから旧経路を削除した。E2Eテストは既定でフラグを切っていたため、一時は旧実装しか検証していなかった。そこで本番コードには取り込まない検証用PRを作り、フラグを強制的にオンにして全テストを回した。古い依存が再び増えていないかと、テストがユーザーの使う新経路を通るかは、別々に確認する必要がある。

### 予測モデルに答えを見せない：過去のウェブを使った学習と再現評価

<a id="radar-latent-time-travel"></a>

- テーマ：能力とエビデンス
- 出典：Latent Space
- 情報経路：Newsletter
- エビデンス区分：取材調査
- 初出日：2026-12-08
- リンク：https://latent.space/p/time-travel/
- 要約：Latent Spaceは既出のParallel Lookback、Perplexity Time Machine、Exa Snapshotなどを例に、予測モデルがウェブ検索を使いながら事後の答えを見ない仕組みを解説した。設問ごとに予測時点を決め、そこまでに閲覧できたページの版だけをモデルに渡し、確定した結果は採点側だけが使う。記事の初出日で絞り込むだけでは足りない。以前から公開されていた記事が、結果判明後に書き換えられていることがあるためだ。

  過去の状況を再現して評価するなら、ページの版、検索順位を決める情報、基盤モデルの学習データの締め切りを分けて点検したい。記事によると、Exaは過去の本文を返す一方、検索には現在の情報を使う。新しいモデル自体が答えを知っている可能性もある。同じ情報締め切りで学習に使っていない設問を比較し、当時のページを取得できなかった例は別に記録すると、点数の意味を判断しやすい。高得点だけでは情報漏れがないことや、実際の予測でも同じ性能が出ることは示せない。
