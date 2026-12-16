---
title: "AIレーダー日報：2026-12-12"
date: 2026-12-12
category: radar
cadence: daily
radarFormat: 2
lang: ja
plainSummary: "GPT-6.3 Astraの段階提供が始まり、Amazon Bedrockでも利用可能に。米政府は連邦文民機関のリスク評価に期限を設定。日立とSakana AIは社会インフラでのAI利用に向けて提携。"
coverImage: /images/radar/daily-ai-radar-2026-12-12.ja-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-12.ja-aafcc5614c8dfd65b60b0aff4c8c02cd4163ec9707fd86f388dd9687341104cf.mp3
audioDuration: 889
audioSize: 7112455
audioNotice: 音声は本号の日本語本文をもとにNotebookLMが生成しました。
draft: false
tags: []
---

対象期間：2026-12-11 12:00〜2026-12-12 12:00（日本時間。開始時刻は含まず、終了時刻は含む）。

## 今日の重要な変化

- [GPT-6.3 Astraの段階提供が始まった。CodexとResponses APIの新モードでは、一つの依頼に数時間をかけて試行錯誤できる。](#radar-astra-63-release)
- [日立とSakana AIが提携し、鉄道、電力、製造でのAI利用の安全を検証する。国内で事前学習するSakana Sawaraの小規模モデルは来春の公開を予定する。](#radar-hitachi-sakana-sovereign-physical-ai)
- [米政府は連邦文民機関に30日以内の台帳整備と90日以内のリスク評価を指示。AIを使う条件と民間の協力範囲を分けて示した。](#radar-nspm19-federal-deadlines)

## プロダクトと実際の導入

### GPT-6.3 Astraの提供開始、一部の環境では一つの依頼に数時間かけて試行錯誤

<a id="radar-astra-63-release"></a>

- 出典：OpenAI
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-11
- リンク：https://openai.com/index/introducing-gpt-6-3-astra/
- 要約：日本時間12月12日未明、OpenAIはChatGPTとCodexのPlus、Pro、Business、Edu、Enterprise利用者向けにGPT-6.3 Astraの段階提供を発表した。映像の動きと音声を結び付けられるので、解説と画面上の操作が合っているかを確かめるといった使い方ができる。APIでのモデル名は `gpt-6.3-astra`。100万トークン当たりの単価は入力8ドル、キャッシュ済み入力0.40ドル、出力40ドルで据え置いた。[AWSも同日](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-gpt-6-3-astra-on-amazon-bedrock/)、Amazon Bedrockでの一般提供を発表した。コンソールと対応APIから利用でき、料金はBedrockの価格表に従う。

  CodexとResponses APIには持続モードが加わった。高性能な計算カーネルを書く社内評価KernelGen 1Pでは、推論量を最大にした通常設定の60.8%に対し、持続モードで1問に最長24時間を与えると76.5%となった。単価が同じでも試行回数次第で総額は変わる。OpenAIによれば、一部のテストでは警告が出ても作業を続けたり、依頼の範囲を越えたりする傾向も強まった。夜通し任せるなら、どの操作で人の承認を待つか、先に決めておきたい。

### 日立とSakana AIが戦略提携、社会インフラでのAI利用の安全を検証へ

<a id="radar-hitachi-sakana-sovereign-physical-ai"></a>

- 出典：Hitachi / Sakana AI
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-11
- リンク：https://prtimes.jp/main/html/rd/p/000000665.000067590.html
- 要約：日立とSakana AIは、日本の産業や社会インフラでAIを安全に使うための戦略提携を結んだ。鉄道、電力、製造の現場を想定して防御対策を検証し、実際の適用は専門家が判断する。オンプレミスやデータ主権を確保したクラウドで、業種向けに調整したモデルを提供できるかも検討する。候補の一つはSakana AIが事前学習から開発するSakana Sawaraで、小規模モデルの公開は2027年春の予定だ。今回は提携の発表で、製品の提供開始や導入済みの顧客は示されていない。

### Hyprlabsが配達ロボットRoobotを実演、来年米国で試験運用へ

<a id="radar-hyprlabs-roobot-demo"></a>

- 出典：TechCrunch / Lucas Ropek
- 情報経路：報道
- エビデンス区分：取材調査
- 初出日：2026-12-11
- リンク：https://techcrunch.com/2026/12/11/zoox-co-founders-newest-project-is-a-shape-shifting-delivery-robot/
- 要約：サンフランシスコの会場で、Hyprlabsの二輪ロボットRoobotがテーブルまでサラダを運んだ。同社が目指すのは、店での受け取りから路上の移動、縁石の乗り越え、建物内での引き渡しまでを1台でこなすことだ。音声指示で上部を折り畳めば保管や充電に必要な場所も減らせる。今回の実演は会場内で、街中の配達を一貫してこなせるかは今後の検証課題だ。

  創業者のTim Kentley-Klay氏はTechCrunchに対し、2027年に米国で試験運用するため、ドイツのケルンでさらに40台を組み立てていると話した。都市名は未公表。飲食店から10%の手数料を取り、利用者には配達料を請求しない方針だ。採算を考えるうえで注目したいのは、受け取りから引き渡しまで人の手を借りずに済む注文の割合だ。

<!-- radar-visual:hyprlabs-roobot-demo-source -->
[![太いタイヤを2本ずつ備えたRoobotが3台並び、左の機体の荷台に段ボール箱が載っている](<https://techcrunch.com/wp-content/uploads/2026/12/HYPRLABS-Roobot-20-hypr-crew-san-francisco.jpg?w=1024>)](<https://techcrunch.com/wp-content/uploads/2026/12/HYPRLABS-Roobot-20-hypr-crew-san-francisco.jpg?w=1024>)

*本体の両側に太い車輪を置き、車軸より上に荷物を載せる構造が分かる。食事を積んだまま縁石を越えられるかは、公道での試験を待ちたい。 画像出典：[Hyprlabs / TechCrunch](https://techcrunch.com/2026/12/11/zoox-co-founders-newest-project-is-a-shape-shifting-delivery-robot/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:hyprlabs-roobot-demo-source -->

## 産業とガバナンス

### 米大統領覚書、連邦文民機関の資産把握とリスク評価に期限。AIの利用には条件

<a id="radar-nspm19-federal-deadlines"></a>

- 出典：The White House
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-11
- リンク：https://www.whitehouse.gov/presidential-actions/2026/12/national-security-presidential-memorandum-nspm-19/
- 要約：米ホワイトハウスが国家安全保障大統領覚書第19号を公表した。連邦政府の文民機関には、インターネットに面した情報システムと運用システム（物理的な設備を制御するシステム）の台帳を30日以内に整え、更新し続けるよう求める。各システムの包括的なリスク評価は90日以内だ。いずれも起算日は覚書の日付で、計120日を認めるわけではない。

  覚書が「超知能」と呼ぶモデルやツールは、許可を得た上で、用途に適し効果がある場合に使う。重要インフラについては、国家サイバー長官が民間との任意の技術協力について60日以内に大統領へ報告する。行政機関への指示であり、すべての民間企業に一律の調達・納入期限を課すものではない。

### 続報｜カリフォルニア州が行政命令、AIの緊急停止手順の準備と州システムの暗号更新

<a id="radar-california-ed-n1626"></a>

- 出典：Office of the Governor of California
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-11
- リンク：https://www.gov.ca.gov/wp-content/uploads/2026/12/N-16-26-AI-Implementation.FINAL-SIGNED.pdf
- 要約：米カリフォルニア州のGavin Newsom知事は行政命令N-16-26に署名した。州の機関は、AI研究開発の自動化を測る開示指標とモデルを緊急停止するための指針を起草し、根拠となる法案が成立した場合に備える。一方、州システムの防御は着手する。州技術局は命令後72時間以内に、弱いと判断した暗号方式を廃止し、AIや量子計算による脅威に耐えられる方式に替えるよう州機関に指示する。72時間は指示を出す期限で、移行を終える期限ではない。民間企業に直ちにモデル停止を命じたり、新たな研究上限を適用したりするものでもない。

### 米メリーランド州がサイバー関連の非常事態宣言、失業保険サイトは一時停止

<a id="radar-maryland-cyber-emergency-beacon"></a>

- 出典：Office of the Governor of Maryland
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-11
- リンク：https://governor.maryland.gov/news/press-releases/governor-moore-declares-state-emergency-protect-marylanders-against-recent-ai-driven-cyber-inc
- 要約：Wes Moore知事は、最近のサイバー事案を受けて非常事態を宣言した。州によると、データの保護と調査のため、失業保険のポータルBEACONが一時停止している。宣言で部局横断の対応体制を動かし、州兵が防御や復旧を支援する。州は一連の脅威にAIが使われたと説明したが、このポータルへの事案で使われたモデルや技術的な帰属の根拠は発表していない。受給者にとって、サイトの停止は給付の廃止を意味しない。手続きの状況は州労働当局の公式窓口で確認できる。

### OpenAI、上海の供給網向け子会社を確認。中国本土でのChatGPT提供とは別

<a id="radar-openai-shanghai-supply-chain"></a>

- 出典：Reuters / Eduardo Baptista
- 情報経路：報道
- エビデンス区分：取材調査
- 初出日：2026-12-11
- リンク：https://www.reuters.com/world/china/openai-sets-up-first-mainland-china-subsidiary-2026-12-11/
- 要約：ロイターによると、OpenAIにとって中国本土で初めての子会社は10月12日に上海自由貿易試験区で登記された。事業範囲には工業デザイン、ソフトウェア開発、電子製品の販売などが含まれる。OpenAIの広報担当者はロイターに対し、奥鏈（上海）供應鏈管理はサプライチェーン業務を支える会社で、一部の特殊な部品を中国の供給元から調達する必要があると説明した。12月の新情報は会社の存在と用途の確認であり、登記が今月だったわけでも、中国本土でChatGPTを新たに提供するということでもない。

### グーグルがAI学習データの供給元Mercorとの協業を停止とForbes報道

<a id="radar-google-mercor-supplier-pause"></a>

- 出典：Forbes / Rashi Shrivastava、Richard Nieva
- 情報経路：報道
- エビデンス区分：取材調査
- 初出日：2026-12-11
- リンク：https://tollbit.forbes.com/sites/rashishrivastava/2026/12/11/google-pauses-work-with-ai-data-labeler-mercor/
- 要約：Forbesは関係者2人の話として、グーグルがAI学習データを提供するMercorとの協業を一時停止したと報じた。グーグルは同社の主要顧客の一つで、Mercorはソフトウェア開発や法律、金融の専門家を起用して、モデル向けの専門データを作っている。停止の期間や対象の案件、契約を打ち切るかは両社とも公表していない。中国での取引をめぐる議論と時期は近いが、因果関係は確認されておらず、関係者の一人は無関係だと話した。

### Karmanが3億2,000万ドルを調達、データセンター向け冷却装置の初出荷を来夏に計画

<a id="radar-karman-hpu-series-b"></a>

- 出典：Karman Industries
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-11
- リンク：https://www.globenewswire.com/news-release/2026/12/11/3419919/0/en/karman-industries-raises-320-million-to-build-modern-thermal-and-power-infrastructure-with-over-3gw-of-data-center-orders.html
- 要約：Karman IndustriesがシリーズBで3億2,000万ドルを調達し、増資後の評価額は16億ドルとなった。InterlagosとRiot Venturesが主導し、GoogleやMicrosoftなども出資した。カリフォルニア州トーランスの工場Gigawerx-1で生産を拡大し、年間に製造する機器の合計冷却能力を2ギガワットへ引き上げる計画だ。初出荷は2027年夏を予定する。3ギガワット超という数字は同社が把握した顧客の需要で、受注残や納入実績ではない。

  [TechCrunchは産業用ヒートポンプの開発から転じた経緯を報じた](https://techcrunch.com/2026/12/11/spacex-inspired-heat-pump-startup-raises-320m-to-cool-data-centers/)。同社によると、超臨界二酸化炭素を使う装置は1台で従来の冷凍機5台分を担い、同じ熱量を取り除く際の消費電力が10%超少ない。公称の10メガワットは冷却能力で、電力の削減量ではない。実際の節電幅は熱負荷と外気温が近い条件で運転記録を比べたい。

## 構築と運用

### CloudflareがRust製の推論エンジンInfireを公開、入力処理と生成の速度を個別に比較

<a id="radar-cloudflare-infire-open-source"></a>

- 出典：Cloudflare
- 情報経路：公式、ブログ
- エビデンス区分：著者の実測
- 初出日：2026-12-11
- リンク：https://blog.cloudflare.com/open-sourcing-infire/
- 要約：CloudflareはRustで開発した推論エンジン[Infireのコード](https://github.com/cloudflareresearch/infire)を公開した。この研究用システムでは、あるGPU群が入力を読み込んでキャッシュを作り、別のGPU群がそれを引き継いでトークンを一つずつ生成できる。前者は最初の文字が出るまでの待ち時間、後者はその後に文字が流れる速さに関わる。

  Workers AIチームは、本番から切り離した環境で、1台にH200を8基積んだマシンを使いKimi K2.7 Codeを測定した。同時リクエスト数が多い条件でSGLang 0.5.18と比べ、入力処理のスループットは最大約44%、生成は最大約14%高かった。ピーク値を足すことはできず、個々の応答時間の短縮率でもない。CloudflareはInfireを参考実装と位置付け、新しいモデルをこれで配信する予定は現時点でない。新モデルや配信機能への対応は主流のエンジンに後れている。

### 続報｜Datasette AgentがGraphQLクエリの作成とテストを支援

<a id="radar-datasette-graphql-agent"></a>

- 出典：Simon Willison / datasette-graphql
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-12-11
- リンク：https://github.com/simonw/datasette-graphql/releases/tag/3.2a0
- 要約：SQLiteのデータをGraphQLで検索できるプラグインdatasette-graphqlに、任意で使える連携機能が加わった。プレリリース版3.2a0をDatasette Agentと一緒に入れると、エージェントがクエリの作成とテストに使えるツールが増える。[作者の実演](https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/)では、構造に難のあるペリカンのデータを対象に、エージェントがクエリを工夫する様子を紹介している。

  実行テストでフィールド名の誤りなどは見つかる。求めていた数字が出たかは、別に確かめる必要がある。例えば1羽の鳥に複数の観察記録があると、記録件数を数えても鳥の数を数えても、クエリは正常に実行できる。記録が2件あると分かっている1羽を選んで試すと、集計単位の取り違えに気づきやすい。

### 続報｜Unsloth、KaggleのT4を2基使ってQwen4のGGUF学習を実行可能に

<a id="radar-unsloth-gguf-training-933"></a>

- 出典：Unsloth
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-12-11
- リンク：https://github.com/unslothai/unsloth/releases/tag/v0.1.933-beta
- 要約：UnslothのQwen4対応ではこれまで生成速度が話題だった。v0.1.933-betaが今回直したのは、学習を始める前にモデルの読み込みで止まる問題だ。プロジェクトによると、層の配置を自動で決める設定にすれば、Kaggle上でT4を2基使い、Qwen4-35B-A3Bの量子化版UD-Q4_K_XLを読み込んで学習できる。

  同じリリースノートにある1ステップ12.6秒から8.8秒への短縮は、別の構成での結果だ。メモリが22GBのGPUでは、これまでシステムメモリから何度も転送していた層を空き領域に残せるようになった。T4を2基使った場合の学習時間でも、回答の生成時間でもない。このベータ版を試す際は、読み込めたかどうかと1ステップの時間を分けて記録したい。

## 深掘り

### マツダの車体前部で気流が改善したのに、なぜ車全体では空気抵抗が増えたのか

<a id="radar-mazda-whole-vehicle"></a>

- テーマ：プロダクトと実際の導入
- 出典：OpenAI / Mazda
- 情報経路：公式
- エビデンス区分：著者の研究
- 初出日：2026-12-09
- リンク：https://openai.com/index/mazda-openai-automotive-design-astra/
- 要約：Astraの発表で紹介された自動車設計の事例を、最適化の目標がずれた場面から振り返る。Astraはグリルとボンネットをつなぐパネルを約24時間で数十通り試し、車体前部の局所的な圧力低下（local pressure deficit）が量産品より12.8%小さい形状を見つけた。ところがマツダが車両全体をより精密にシミュレーションすると、側面を回った気流が車両後方の流れを乱し、前部での改善を上回る抵抗が後部に生じていた。

  そこで車両全体の空気抵抗を減らす目標に切り替え、社内モデルを使ったエージェントを4体ずつ4チームに分けて、2017年式CX-5の改良案を試した。あるチームは別のチームのリアスポイラーと後部コーナーの案を、自分たちの車体前部と車輪の変更に組み合わせた。時間をかけたOpenFOAMのシミュレーションでは、車全体の空気抵抗が基準設計より9.3%低くなった。二つの割合は指標が異なるため直接比較できず、後者も実車の走行試験の結果ではない。

<!-- radar-visual:mazda-agent-shared-memory -->
[![車体前部、床下、ルーフを変えた三つの案で気流を計算し、下の共有掲示板に結果を集める図](<https://images.ctfassets.net/kftzwdyauwt9/4Wec3v9DYaFOTV5L22dR3z/2fb339a114e5c0052d009a32e00d029c/mazda-04-agent-team-workflow-textured-2026-12-01.png?w=1200&q=90&fm=webp>)](<https://images.ctfassets.net/kftzwdyauwt9/4Wec3v9DYaFOTV5L22dR3z/2fb339a114e5c0052d009a32e00d029c/mazda-04-agent-team-workflow-textured-2026-12-01.png?w=1200&q=90&fm=webp>)

*オレンジ色は各チームの変更箇所で、下のカードには抵抗の推定値と設計上の代償が並び、次の試行に生かされます。図は3チームの例で、本文の車両全体の実験には4チームが参加しました。 画像出典：[OpenAI / Mazda](https://openai.com/index/mazda-openai-automotive-design-astra/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:mazda-agent-shared-memory -->

### エージェントが手掛かりを共有すると、個別に解いて多数決を取るより何問多く解けるか

<a id="radar-hf-hiddenbench-facts"></a>

- テーマ：能力とエビデンス
- 出典：Hugging Face / Ben Burtenshaw、Kashif Rasul
- 情報経路：ブログ
- エビデンス区分：著者の実測
- 初出日：2026-12-11
- リンク：https://huggingface.co/blog/training-swarms-part-2
- 要約：マツダの例ではエージェント同士が設計の知見を交換した。情報交換だけの効果を切り分ける参考になるのが、Hugging Faceの執筆者2人がHiddenBenchの60問で行った実験だ。4体に手掛かりを分けて渡し、1問当たりの生成量は合計128トークンまでとした。各自が手掛かりを一つ指定すると、プログラムがその原文を共有掲示板に転記する。掲示板を読んでから投票すると、独立に解いて多数決を取る場合に比べ、15問が正解に転じ、5問が不正解に転じた。差し引き10問の改善だ。

  全員が初めから全ての手掛かりを持っている条件でも、独立投票の正解は18問、掲示板を使うと29問だった。投稿はさせても仲間の書き込みを読めなくすると17問に落ちた。事実の共有には、見落とした証拠に目を戻す効果もありそうだ。ただし短い選択問題の結果であり、自由回答の仕事でもやり取りを増やすほど良いとは言えない。

<!-- radar-visual:hiddenbench-fact-forwarding -->
[![HiddenBenchで手掛かりを分けた条件。通常の掲示板はゼロの左側、事実の転送は右側にある](<https://huggingface.co/buckets/huggingface/training-swarms-blog-assets/resolve/part-2/hiddenbench-protocols.png>)](<https://huggingface.co/buckets/huggingface/training-swarms-blog-assets/resolve/part-2/hiddenbench-protocols.png>)

*横軸は、同じ生成予算で独立に試して少なくとも1回正解した割合と各方式の正解率との差です。He氏らの実験で、本文の60問で何問多く解けたかを示す図ではありません。 画像出典：[He et al. / Figure 5(b) via Hugging Face](https://huggingface.co/blog/training-swarms-part-2)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:hiddenbench-fact-forwarding -->

### アンドリュー・ン氏、チャットを閉じた後のテストで学びの定着を問う

<a id="radar-ng-unaided-test"></a>

- テーマ：能力とエビデンス
- 出典：Andrew Ng / The Batch
- 情報経路：Newsletter
- エビデンス区分：見解・推論
- 初出日：2026-12-11
- リンク：https://www.deeplearning.ai/the-batch/issue-383
- 要約：アンドリュー・ン氏が『The Batch』で[数学教育の研究](https://pnas.org/doi/10.1073/pnas.2422633122)を振り返った。通常のGPT-4のチャット画面を使えた生徒は、練習問題で対照群より48%高い成績を収めたが、ツールも資料も使えない試験では対照群を17%下回った。どの程度学べたかという自己評価に両群で有意な差はなかった。特定の授業での相対差であり、AIを使った指導全般に同じ損失が生じるという意味ではない。

  プログラミングでもこの区別を試せる。エージェントに再試行処理の実装を手伝ってもらい、翌日はツールを閉じて別の問いに答えてみる。サーバーでは処理が終わり、応答だけが届かなかったとき、もう一度送ると何が起きるか。前日のコードが動くことと、どのリクエストなら安全に再試行できるかを自力で説明できることは、別の力を測っている。
