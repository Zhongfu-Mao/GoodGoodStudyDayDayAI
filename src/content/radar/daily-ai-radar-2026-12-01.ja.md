---
title: "AIレーダー日報：2026-12-01"
date: 2026-12-01
category: radar
cadence: daily
radarFormat: 2
lang: ja
plainSummary: "Anthropicが次の事前学習を延期。Googleは検索履歴と学習への利用を切り分け、AppleはSiri AIの報道提携を発表した。AWSの業務ソフトの提供時期とタイのスーパー10店舗での試験も追う。"
coverImage: /images/radar/daily-ai-radar-2026-12-01.ja-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-01.ja.mp3
audioDuration: 1155
audioSize: 9241539
audioNotice: 音声は本号の日本語本文をもとにNotebookLMが生成しました。
draft: false
tags: []
---

対象期間：2026-11-30 12:00から2026-12-01 12:00まで（日本時間、開始を含まず終了を含む）。

## 今日の重要な変化

- [Anthropicが次の事前学習を少なくとも6週間延期。新モデルを次の研究に使う際の14日間の制限とは別だ。](#radar-dario-pace-frontier-part-2)
- [Googleでは検索履歴を残しながら、今後の操作を生成AIの学習対象から外せるようになる。](#radar-google-search-training-control)
- [AWSのQuickでは文書、表計算、スライドをエージェントと共同編集できる。プレビューは2カ月に分けて始まる。](#radar-quick-suite-preview)

## 産業とガバナンス

### Anthropicが次世代モデルの事前学習を少なくとも6週間延期

<a id="radar-dario-pace-frontier-part-2"></a>

- 出典：Dario Amodei
- 情報経路：ブログ
- エビデンス区分：公表資料
- 初出日：2026-11-30
- リンク：https://darioamodei.com/post/we-must-pace-the-frontier-part-2
- 要約：Anthropicのダリオ・アモデイCEOは、11月に始める予定だった次世代モデルの事前学習を早くても翌年1月まで延期したと明かした。重みの保護とアライメントを強化するためだ。また、従来の能力を上回るモデルを学習させた後、最初の14日間はそれを次のモデルの能力向上に使わない試みを始める。安全性やアライメントの研究は対象外。法律に盛り込む案として挙げた60～90日間は、社内で試す期間とは異なり、法定の義務でもない。

### Google、検索履歴の保存と生成AIの学習への利用を切り分け

<a id="radar-google-search-training-control"></a>

- 出典：Google
- 情報経路：公式、ブログ
- エビデンス区分：公式発表
- 初出日：2026-11-30
- リンク：https://blog.google/products-and-platforms/products/search/search-services-history-controls/
- 要約：検索履歴を残すには、生成AIの学習への利用にも同意しなければならないのか。Googleは検索サービスの履歴設定に独立したスイッチを追加すると発表した。履歴を有効にしたまま、検索、マップ、ショッピングなどでの以後の操作を生成AIの学習に使わないよう指定できる。今後数カ月かけて世界で順次導入する。対象は設定後の操作で、過去の学習を取り消す機能ではない。

### Appleが報道各社と提携、Siri AIの回答から記事へ

<a id="radar-siri-news-partnerships"></a>

- 出典：Apple
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-30
- リンク：https://www.apple.com/newsroom/2026/11/apple-partnerships-expand-access-to-news-content-in-siri-ai-responses/
- 要約：AppleはAP通信、BBC、CNN、英ガーディアンなどとの商業提携を発表した。Siri AIは一般的な質問に答える際、提携先の過去の記事と最新の報道を参照し、回答から記事の掲載元へ移動できるようにする。増えるのは回答に使える情報源だ。契約金額は非公表で、有料記事を購読なしで読めるという発表でもない。

### NVIDIAと協力企業4社、イスラエルで20万基超のGPUを段階的に導入へ

<a id="radar-nvidia-israel-capacity"></a>

- 出典：NVIDIA
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-30
- リンク：https://nvidianews.nvidia.com/news/nvidia-and-partners-power-israels-ai-infrastructure-buildout
- 要約：NVIDIAによると、Crusoe、Highrise AI、Nebius、SDS AIの4社は、イスラエルでBlackwellとRubinシリーズのGPUを計20万基超導入する。現地の企業や研究機関がモデルの学習と推論に利用する施設が2030年にかけて順次稼働する。例えばSDS AIが2027年に追加を予定するRubin GPU 30,240基は、2029年までに計10万基に増やす計画の一部だ。二つの数字は足せず、計画全体の規模も今すぐ借りられる計算能力を示すものではない。

### NVIDIA、米国外のGPU特化型クラウド事業者に機器の確認を求める方針

<a id="radar-nvidia-neocloud-compliance"></a>

- 出典：NVIDIA
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-30
- リンク：https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs
- 要約：NVIDIAは、米国外のGPU特化型クラウド事業者（ネオクラウド）にFleet Intelligenceの利用を義務づける方針を発表した。米商務省産業安全保障局（BIS）の監査に備え、機器の識別情報と設置場所を確認できるようにする。同社はCEOと取締役会に報告する最高コンプライアンス責任者の職も新設し、発表時点では社外の候補者を検討していた。全顧客を対象とする措置ではなく、米政府の新規制でもない。

### EUの産業AI構想、計算能力の増強を提案。欧州委は来年3月に進捗を点検

<a id="radar-eu-industrial-ai-blueprint"></a>

- 出典：European Commission
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-30
- リンク：https://ec.europa.eu/commission/presscorner/api/files/document/print/en/ip_26_2617/IP_26_2617_EN.pdf
- 要約：EUの産業AI担当特使ジム・ハーゲマン・スナーベ氏がフォンデアライエン欧州委員長に構想を提出した。医療、交通、先端製造など六つの重点分野を挙げ、十の取り組みを提案。世界の計算能力に占める欧州の割合を15％に引き上げる案も含む。2030年の将来像と今後12カ月で取る具体策を分けて示した。欧州委員会は提案を検討し、2027年3月に進捗を点検する。15％は目標案で、現在のシェアでも法的義務でもない。

### Hugging Faceで増えるエージェントの行動記録

<a id="radar-hf-open-source-state"></a>

- 出典：Hugging Face
- 情報経路：ブログ
- エビデンス区分：著者の研究
- 初出日：2026-11-30
- リンク：https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026
- 要約：Hugging Faceの秋季報告によると、11月20日時点でHubには公式ベンチマークが63件あり、4月の閲覧機能の導入後、エージェントの行動記録を示すタグが付いた公開データセットは850件を超えた。答えに至る過程を追いやすくなった一方、調査対象の人気モデルの約半数は学習用ハードウェアを明かしていない。実験を再現するには依然情報が足りない。集計範囲はHubで観測できる活動に限られる。

## プロダクトと実際の導入

### AWSがQuickの文書・表計算・スライドを発表、プレビューは段階的に

<a id="radar-quick-suite-preview"></a>

- 出典：Amazon / AWS
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-30
- リンク：https://www.aboutamazon.com/news/aws/aws-quick-ai-for-work
- 要約：AWSはQuick Docs、Quick Sheets、Quick Slidesを発表した。例えば営業担当者が顧客管理システムで商談を更新すると、財務部門の予測表にも反映され、担当者とエージェントが同じファイルで変更を確認できる。顧客向けプレビューはDocsが12月、SheetsとSlidesが2027年1月の予定だ。月間15万人超という数字はDocsの基盤技術を使うAmazon社員の人数で、外部の利用者数ではない。

### タイのBig Cが10店舗で値引き時期を提案、生鮮食品の廃棄が3～5％減少

<a id="radar-big-c-store-pilot"></a>

- 出典：AWS / Big C
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-30
- リンク：https://press.aboutamazon.com/aws/2026/11/big-c-takes-agentic-ai-from-online-to-in-store-floor-with-aws-cutting-fresh-food-waste-by-up-to-5-in-early-pilots
- 要約：朝一番にどの生鮮品を値引きするか。タイの小売大手Big Cは売上上位の10店舗で、AWS Quickを使った店長向けアシスタントを試している。商品ごとの在庫、販売実績、期限を照合し、値引きや販促の候補を毎朝優先順に示す。AWSによると、試験の初期段階で生鮮食品の廃棄は3～5％減った。比較対象の店舗や観測期間は公表されておらず、タイ全土の1,750店舗でも同じ効果が出るとは限らない。

### Amazon Connect、通話後の返金手続きまで追跡

<a id="radar-connect-case-resolution"></a>

- 出典：Amazon / AWS
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-30
- リンク：https://www.aboutamazon.com/news/aws/amazon-connect-new-agentic-ai-capabilities
- 要約：届いた品が違い、窓口が返金を約束した。その後は誰が手続きを進めるのか。Amazon Connect Customerの新機能Resolutionsは注文の照合、返品ラベルの送付、返金の開始と進捗通知を担う。会社の定めた金額を超えると人の承認が要る。複数のエージェントが関わる場合は個別に採点し、どこで対応が滞ったかを調べられる。返金はAmazonの例示で、実際の解決率を示したものではない。

### Canvaはなぜポスターの生成と編集を分けるのか

<a id="radar-canva-ai-feedback-loop"></a>

- 出典：Latent Space / Canva
- 情報経路：Newsletter、ブログ
- エビデンス区分：公式発表
- 初出日：2026-11-30
- リンク：https://latent.space/p/canva/
- 要約：CanvaのAI研究責任者によると、Craftはまずレイアウトを決め、次に画像を生成し、文字の読みやすさやコントラストなど九つの基準で評価する。初稿で満たせる要望は、同氏の感覚では7～8割。残りは編集画面で、例えばポスターの文字を残してBrushで背景だけを変える。割合は本人の見立てで、全タスクを一律に測った結果ではない。Craft自体は先月公開され、今回のインタビューで設計の考え方が明かされた。

<!-- radar-visual:canva-brush-editing -->
[![Canva AIでBrush Betaを選び、スポーツポスターの背景に動きを加える修正を依頼する画面](<https://media.beehiiv.com/uploads/asset/file/3ecf278c-3441-4925-b7a4-11f0e95e41ff/image.png>)](<https://media.beehiiv.com/uploads/asset/file/3ecf278c-3441-4925-b7a4-11f0e95e41ff/image.png>)

*左下のBrush Betaの選択と、背景に動きを加える自然言語の依頼に注目してください。独立した一枚を出すだけでなく、既存ポスターの編集へモデルを組み込む例です。元記事の製品デモ画面であり、編集成功率やモデル順位の比較実験ではありません。 画像出典：[Latent Space / Canva](https://latent.space/p/canva/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:canva-brush-editing -->

### Netomiは在庫や閲覧状況に応じてページを更新

<a id="radar-netomi-adx"></a>

- 出典：OpenAI / Netomi
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-30
- リンク：https://openai.com/business/customer-stories/netomi-2026/
- 要約：OpenAIが紹介したNetomiのADX Studioは、商品、コンテンツ、ブランドの方針、許可された操作をあらかじめ関連付ける。訪問後は在庫や閲覧状況が変わった部分だけを再検討し、情報が不足すれば短い質問を挟む。変更前に架空の訪問者で動作を試す機能もある。掲載されたのは仕組みの説明で、個別の顧客の購入率、応答時間、費用の変化は示されていない。

## 能力とエビデンス

### Ai2、Olmicroの小型モデル5種と学習途中のチェックポイント1,707件を公開

<a id="radar-olmicro-open-suite"></a>

- 出典：Ai2 / Olmicro
- 情報経路：ブログ、GitHub
- エビデンス区分：著者の研究
- 初出日：2026-11-30
- リンク：https://huggingface.co/blog/allenai/olmicro
- 要約：Ai2は2億7,500万から27億パラメータまでの基盤モデル5種を、訓練コード、データの配合、学習途中のチェックポイント1,707件とともに公開した。OlmicroはGated DeltaNetを4層重ねるごとに全注意層を1層置く。5種とも64Kの文脈を扱える。27億版で65,536トークンを処理するとき、文脈の保持に必要なメモリは推計1.55 GiBで、同規模の全注意方式の約5分の1。重みの容量は含まない。[リポジトリ](https://github.com/allenai/olmicro)は元の学習データを完全には再現できない点も明記している。

<!-- radar-visual:olmicro-hybrid-layers -->
[![深緑のGated DeltaNet四層とピンクの全注意一層からなるOlmicroの反復単位](<https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/hjImMsKNQkcLVN_zENYsY.png>)](<https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/hjImMsKNQkcLVN_zENYsY.png>)

*四つの循環層は固定サイズの状態を保ち、最後の全注意層だけKVキャッシュが文脈とともに増えます。4対1は層数の比で、総メモリ、速度、精度の改善倍率ではありません。重みや実行時の費用は別に数えます。 画像出典：[Ai2 / Olmicro](https://huggingface.co/blog/allenai/olmicro)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:olmicro-hybrid-layers -->

### IBMのGranite、文字起こしをせずにページ画像を検索

<a id="radar-granite-vision-retrieval"></a>

- 出典：IBM Granite
- 情報経路：ブログ
- エビデンス区分：著者の研究
- 初出日：2026-11-30
- リンク：https://huggingface.co/blog/ibm-granite/granite-embedding-748m-vision-r2
- 要約：報告書のどのページに目当ての図があるか。IBMのGranite Embedding Vision R2は7億4,800万パラメータのモデルで、ページ画像のまま検索や再順位付けができる。IBMの測定ではH200を1基使い、毎秒35.3ページを符号化した。索引は1ページ当たり単一ベクトルで約1.5 KiB、複数ベクトルで約147 KiB。前者で候補を絞ってから詳しく並べ直す使い方もできる。毎秒のページ数は索引作成時の速度で、検索の応答時間ではない。

### Granite Docling V2、ページの段落や表、数式を復元

<a id="radar-granite-docling-v2"></a>

- 出典：IBM Granite / Docling
- 情報経路：ブログ
- エビデンス区分：公式発表
- 初出日：2026-11-30
- リンク：https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models
- 要約：決算資料のページを見つけたら、次に数字がどの列に属するかを知りたい。IBMのGranite Docling V2は画像から表、数式、見出し、座標、読む順序を取り出し、Doclingを通じてMarkdown、HTML、JSONに変換する。20億版と5億版をいずれもApache 2.0で公開した。開発チームの十項目の変換テストでは大きいモデルが精度で優れ、小さいモデルは処理量を重視する。導入時には表が密集した資料や不鮮明なスキャンでも確かめたい。

## 構築と運用

### AutoFAで失敗の原因を探る。間違ったのはモデルか、設問か

<a id="radar-autofa-failure-analysis"></a>

- 出典：NVIDIA
- 情報経路：ブログ、GitHub
- エビデンス区分：著者の研究
- 初出日：2026-11-30
- リンク：https://huggingface.co/blog/nvidia/autofa
- 要約：グラフから答えを一つに絞れないと気付きながら、モデルが選択肢を一つ選んだ。正答率だけでは、図を読めなかったのか、必ず答えるべきだと考えたのか分からない。NVIDIAの[AutoFA](https://github.com/NVIDIA/AutoFA)はモデル、評価の仕組み、設問のどこに問題があるかを既知の分類で調べる。同時に実行記録から新たな原因を推定し、繰り返し使える検出器を作る。検出した事例が本当にその説明に合うかは、元の記録に戻って確かめる。

<!-- radar-visual:autofa-two-lenses -->
[![評価軌跡から任意の事前検査、既知分類と未知失敗の探索を経て証拠付きレポートへ進むAutoFAの図](<https://cdn-uploads.huggingface.co/production/uploads/69aab74c580c07b8490490b2/tw3ZkPLi9QMIIUu8ldBM_.png>)](<https://cdn-uploads.huggingface.co/production/uploads/69aab74c580c07b8490490b2/tw3ZkPLi9QMIIUu8ldBM_.png>)

*左は既存分類への整理、右は軌跡から新しい機構を仮説化し再利用可能な検出器を書く経路です。両方が元の軌跡と採点証拠を使います。下のレポートは調査の入口で、検出やモデルの再確認だけでは原因の独立証明になりません。 画像出典：[NVIDIA / AutoFA](https://huggingface.co/blog/nvidia/autofa)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:autofa-two-lenses -->

### 続報｜Antigravityの開発責任者が語る、45分かかるテストの影響

<a id="radar-antigravity-verifiable-repos"></a>

- 出典：Google / Varun Mohan
- 情報経路：公式、ブログ
- エビデンス区分：公式発表
- 初出日：2026-11-30
- リンク：https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/
- 要約：GoogleのVarun Mohan氏は、テスト一式に45分かかる環境では、エージェントが一度の作業で失敗の発見から修正、再確認まで済ませにくいと説明した。従来の複数エージェントの連携に加え、コンパイルや静的解析、短時間のテストで安定した結果を返し、実行環境を分け、仕様を更新しておくよう勧めている。開発側の経験に基づく話で、テスト短縮前後の失敗率を比べた結果ではない。

### Armのオフライン通訳、聞き取り・翻訳・読み上げで異なる対応言語

<a id="radar-arm-offline-translation"></a>

- 出典：Arm
- 情報経路：ブログ
- エビデンス区分：著者の実測
- 初出日：2026-11-30
- リンク：https://huggingface.co/blog/Arm/edge-ai-in-wonderland
- 要約：Armは音声区間の検出、音声認識、翻訳、音声合成を端末上でつなぐ通訳を実演した。認識用のParakeetは欧州の25言語、翻訳用のHy-MT2は公称33言語、読み上げに使えるQwen3-TTSは10言語に対応する。実際に二つの母語で会話できるかは、各段階の入力と出力の組み合わせで決まる。端末別に一連の処理時間や消費電力を測った数値は示されていない。

## 深掘り

### Airbnbは1％の改善を採点のばらつきとどう見分けるか

<a id="radar-airbnb-eval-pipeline"></a>

- テーマ：構築と運用
- 出典：ByteByteGo / Airbnb Engineering
- 情報経路：Newsletter、ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-30
- リンク：https://blog.bytebytego.com/p/airbnbs-same-day-bug-fix-pipeline
- 要約：ByteByteGoが11月30日に解説したのは、[Airbnbが7月に公開した事例](https://medium.com/airbnb-engineering/from-weeks-to-a-day-how-we-made-llm-evaluation-fast-enough-to-iterate-on-14e2d35198b4)だ。見極めたい改善幅は1～3％なのに、同じデータを採点し直すだけで約1％ぶれた。そこで参照回答を入力例と生成設定ごとに保存し、評価結果も出力や採点設定、指標に応じて再利用した。変わっていない部分を再計算せず、修正の影響を受けた例に集中できる。採点のばらつきは減っても、採点基準そのものが正しいかは別途確認が要る。

### 書き手5人は何をAIに任せ、どこで自分の判断を残すか

<a id="radar-every-writing-workflows"></a>

- テーマ：プロダクトと実際の導入
- 出典：Every / Laura Entis
- 情報経路：Newsletter、ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-30
- リンク：https://every.to/p/five-setups-for-getting-ai-to-write-like-you
- 要約：Everyが取材した書き手5人の中には、好みを直せるルールにまとめて別のエージェントに点検させる人、複数の下書きを段落ごとに選び理由を残す人、手本を自分で書いてから残りを任せる人がいた。比べてみると、元の文章に加え、なぜ一文を直したのかが次の原稿の手掛かりになる。主張の選択や引用の確認は今も本人が担い、短縮できた時間も自己申告だ。
