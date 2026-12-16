---
title: "AIレーダー日報：2026-12-15"
date: 2026-12-15
category: radar
cadence: daily
radarFormat: 2
lang: ja
plainSummary: "OpenAIがMacのデスクトップをリアルタイムに操作するSkydiveの提供を開始。新しいGemini Agentはまず4カ国で展開し、Liveは通話後も作業を続ける。Oracleはクラウド基盤の売上高が伸び、容量の前倒し提供に伴い設備投資も先行した。"
coverImage: /images/radar/daily-ai-radar-2026-12-15.ja-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-15.ja.mp3
audioDuration: 1325
audioSize: 10599070
audioNotice: 音声は本号の日本語本文をもとにNotebookLMが生成しました。
draft: false
tags: []
---

## 今日の重要な変化

- [SkydiveがMacで提供開始。ChatGPTがデスクトップを操作する様子を見ながら、指示を変えたり操作を取り戻したりできる。](#radar-skydive-mac-rollout)
- [Geminiが質問、計画、バックグラウンド作業を一つの会話にまとめる。新しいAgentはまず4カ国で展開し、モバイル版Liveとは提供範囲が異なる。](#radar-gemini-agent-live-rollout)
- [Oracleはデータセンター容量の前倒し提供でクラウド基盤の売上高を伸ばした一方、設備投資も先行した。完了した資金調達と、将来の資金が足りるという見通しは別だ。](#radar-oracle-q2-capacity-cashflow)

## プロダクトと実際の導入

### OpenAIがMac向けSkydiveを提供開始、操作を見守りながらいつでも交代

<a id="radar-skydive-mac-rollout"></a>

- 出典：OpenAI
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-14
- リンク：https://openai.com/index/meet-skydive/
- 要約：OpenAIがmacOS版ChatGPTアプリでSkydiveの提供を始めた。テキストや音声で指示すると、デスクトップ上でクリック、入力、画面の移動などを行う。動いている最中も指示を変えたり、マウスを動かして操作を取り戻したり、その場で停止したりできる。対象は欧州経済領域・英国・スイスを除くProユーザーと、世界のBusiness Premiumユーザー。Windows版は未提供で、利用分は既存のChatGPTとCodexの利用枠に計上される。

  OpenAIが同じGPT-6.1 Terraで新旧のPC操作機能を比較したところ、新しい情報を見てクリックするまでの応答は、Skydiveの標準モードで従来のFastモードの17倍の速さだった。デスクトップ作業を評価するOSWorld 2.1では、1タスク当たり約11分から約2分に短縮され、正確性は同程度だったという。いずれもOpenAIの測定で、個々の操作が速くなった比率はタスク全体には当てはまらない。アプリやページの読み込みが遅ければ、Skydiveも待つことになる。

<!-- radar-visual:skydive-mac-rollout-source -->
[![上段は画面取得、送信、操作、再取得の順。下段は映像、音声、操作を同じ時間軸に並べている](<https://images.ctfassets.net/kftzwdyauwt9/kelmdpx32kKDJ1PzZTPnX/9521875fc7cd549bdc03e5a3707488ec/meet-skydive-filmstrip-desktop-light.png?w=3840&q=90&fm=webp>)](<https://images.ctfassets.net/kftzwdyauwt9/kelmdpx32kKDJ1PzZTPnX/9521875fc7cd549bdc03e5a3707488ec/meet-skydive-filmstrip-desktop-light.png?w=3840&q=90&fm=webp>)

*従来は操作のたびに新しいスクリーンショットが必要だった。Skydiveはクリック中も画面を受け取り、ユーザーは様子を見ながら指示を変えられる。 画像出典：[OpenAI](https://openai.com/index/meet-skydive/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:skydive-mac-rollout-source -->

### Geminiの新しいAgentは一つの会話に作業を集約、Liveは通話後も続行

<a id="radar-gemini-agent-live-rollout"></a>

- 出典：Google
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-14
- リンク：https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/
- 要約：Googleは米国、カナダ、オーストラリア、韓国の対象ユーザーに、新しいGemini Agentを無料で順次提供し始めた。質問や計画の流れが一つの会話に残るので、たとえば美術館の開館時間を確認したあと、そのまま次の手配をバックグラウンドで任せられる。接続したメールやカレンダーを基に、必要な予定や用件を知らせることもできる。メッセージの送信や購入の確定といった重要な操作には、引き続きユーザーの承認が要る。従来の日常タスク機能は190カ国以上で無料提供されているが、今回の新しいAgentの提供範囲とは異なる。

  AndroidとiOSのGemini Liveは別に展開される。Liveの提供地域で70以上の言語・方言に対応するが、現時点では英国と欧州経済領域を除く。音声・カメラ・画面共有を使って作業を頼み、通話を終えても裏で続けてもらえる。

### Appleの27.3でSiri AIが対応を拡大、Watchの音声機能2つはベータのまま

<a id="radar-apple-siri-273-beta-boundary"></a>

- 出典：Apple Newsroom、TechCrunch
- 情報経路：公式、報道
- エビデンス区分：公表資料
- 初出日：2026-12-14
- リンク：https://www.apple.com/newsroom/2026/12/apple-expands-siri-ai-to-be-even-more-helpful-with-27-3-software-updates/
- 要約：Appleが27.3ソフトウェアアップデートの配信を始めた。対応端末では、ベータ版のSiri AIがさらに多くのApple製アプリで、写真の整理や特定のメールを指定フォルダへ移すといった作業をこなせるようになる。iPhone、iPad、Mac、Apple Watch、Vision Proでは、繁体字中国語、ノルウェー語、トルコ語、ベトナム語が加わる。利用可否は端末、言語、地域による。

  一方、Apple Watchでその場の会話を要約するSiri Recapと、直前の発言を文字起こしで振り返るLive Rewindは正式版に入らなかった。Appleは[TechCrunchに対し](https://techcrunch.com/2026/12/14/apple-says-siri-recap-and-live-rewind-wont-ship-with-its-latest-software-update/)、両機能を開発者向け・一般向けのベータ版に残し、利用者らの意見を受けて改良を続けると説明した。正式な提供日は示していない。

<!-- radar-visual:apple-siri-273-beta-boundary-source -->
[![iPhoneのSiriが12月8日の会議について、翌朝の新しい時間を提案したと回答している](<https://www.apple.com/newsroom/images/2026/12/apple-expands-siri-ai-to-be-even-more-helpful-with-27-3-software-updates/article/Apple-Siri-AI-app-intents_inline.jpg.large.jpg>)](<https://www.apple.com/newsroom/images/2026/12/apple-expands-siri-ai-to-be-even-more-helpful-with-27-3-software-updates/article/Apple-Siri-AI-app-intents_inline.jpg.large.jpg>)

*ユーザーが指定したのは「次に時間が空くとき」。Siriは翌日の8時から8時半までを提案したと答えており、相手が承諾したとは表示されていない。 画像出典：[Apple](https://www.apple.com/newsroom/2026/12/apple-expands-siri-ai-to-be-even-more-helpful-with-27-3-software-updates/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:apple-siri-273-beta-boundary-source -->

## 産業とガバナンス

### Oracleのクラウド基盤売上高が146%増、前倒し提供で設備投資も先行

<a id="radar-oracle-q2-capacity-cashflow"></a>

- 出典：Oracle / PR Newswire
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-14
- リンク：https://www.prnewswire.com/news-releases/oracle-announces-strong-q2-results-beating-revenue-guidance-by-nearly-1-billion-302966986.html
- 要約：Oracleが公表した2027年度第2四半期の売上高は約221億ドルで前年同期比38%増、クラウド基盤（IaaS）の売上高は約100億ドルで146%増だった。同社によると、米テキサス州アビリーンのギガワット級AIデータセンター拠点は予定より早く完成した。容量を前倒しで引き渡したことはクラウド売上高を押し上げたが、関連する設備投資も早まった。四半期の営業キャッシュフローは約64億ドルのプラスで、設備投資を差し引いたフリーキャッシュフローは約244億ドルのマイナスだった。

  Oracleは同四半期に普通株と優先債の発行を完了し、発行費用を差し引く前の総額で約200億ドルを調達した。発行完了後、経営陣は、顧客の前払い、顧客によるハードウェア提供、取引先による融資などの取り決めも合わせ、既存債務の借り換えを除く2027年度から2030年度までの投資資金を確保したと説明している。発行は完了したが、投資期間全体を賄えるというのは同社の見通しであり、フリーキャッシュフローが黒字に転じたわけではない。

### PerplexityのCEO、前回の調達時の評価額は350億ドルと公表

<a id="radar-perplexity-valuation-disclosure"></a>

- 出典：Aravind Srinivas（Perplexity）
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-14
- リンク：https://www.linkedin.com/feed/update/urn:li:activity:7538273805308391425/
- 要約：Perplexityの共同創業者兼CEOのAravind Srinivasは年末報告で、直近の資金調達を350億ドルの評価額で終えたと明かした。NVIDIAから大きな支援を受けたという。調達額やNVIDIAの具体的な出資額、評価額が出資前か出資後かは公表していない。

  今回新たに分かったのは、前回のラウンドで付いた評価額だ。350億ドルはPerplexityが受け取った資金ではなく、投稿日が取引の完了日というわけでもない。

### AWSとシンガポールが覚書、データセンター容量100 MWの追加割り当てを計画

<a id="radar-aws-singapore-100mw-mou"></a>

- 出典：AWS、Singapore Economic Development Board
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-14
- リンク：https://press.aboutamazon.com/aws/2026/12/aws-and-edb-sign-memorandum-of-understanding-on-proposed-100mw-of-new-data-centre-capacity-in-singapore
- 要約：AWSとシンガポール経済開発庁（EDB）は、シンガポールのデータセンター容量100 MWをAWSに追加で割り当てる計画について、覚書を交わした。国内企業や公共部門、周辺地域で事業を展開する企業のクラウド・AI需要を見込む。両者はAI活用の促進や人材育成でも連携の方法を探る。

  割り当ての条件はまだ調整中だ。100 MWは計画の規模であって、最終承認や稼働を示す数字ではない。利用者が今すぐ使えるクラウド容量が増えたわけでもない。

### Karaがシードで820万ドルを調達、合成ダイヤモンドでチップの熱を広げる

<a id="radar-kara-diamond-seed"></a>

- 出典：Aarin Jhaveri（Kara）、TechCrunch
- 情報経路：公式、報道
- エビデンス区分：公表資料
- 初出日：2026-12-14
- リンク：https://www.linkedin.com/posts/aarin-jhaveri_today-were-excited-to-announce-our-82m-activity-7538299288586502144-X4_V
- 要約：Kara創業者のAarin Jhaveriは、Initialized Capitalが主導し、Y CombinatorやPaul Grahamらエンジェル投資家が参加する820万ドルのシード調達を発表した。[TechCrunchの取材](https://techcrunch.com/2026/12/14/kara-raises-8-2m-to-cool-ai-chips-with-lab-grown-diamonds/)によると、同社が開発しているのは、合成ダイヤモンドを使ったチップの熱拡散層だ。局所に集中する熱を広い面に逃がし、既存の空冷・液冷システムで取り除けるようにする。ダイヤモンドでAIプロセッサそのものを作ったわけではない。

  Karaはサンプルの出荷を始め、試験導入の契約や発注も得ている。チップにどう接合するかが重要で、わずかな隙間でも熱の移動を妨げる。自社製品の性能データはまだ公表されておらず、サンプルや試験導入から大規模な採用までは判断できない。

## 構築と運用

### Windows App SDKの実験版、動画の超解像にGPU対応を追加

<a id="radar-windows-small-vsr-models"></a>

- 出典：Microsoft Applied Sciences Group
- 情報経路：ブログ
- エビデンス区分：著者の研究
- 初出日：2026-12-14
- リンク：https://commandline.microsoft.com/small-models-real-time-frames-bringing-streaming-super-resolution-to-windows-11-pcs/
- 要約：Microsoftは、顔、映像内の文字、ゲーム配信、手ぶれ補正の4用途に特化した、非生成型の小型モデル7種を開発した。約200 KBなのは、そのうち顔向けのINT8 CPUモデルだ。FoldNetでは学習時に複数の並列経路を使い、学習後に線形にまとめられる経路を一つの畳み込みに畳み込む。端末でフレームごとに処理するときには、学習用の大きなネットワークを動かさずに済む。

  モデルはWindows App SDK 2.6.6の実験版で利用できる。従来のCPU・NPUに加えてGPUが選べるようになったが、使える処理経路は用途とハードウェアに依存する。開発者はアプリに動画超解像（VSR）APIを組み込む必要があり、すべてのWindowsアプリの画質が自動で上がるわけではない。ゲーム向けにWindowsに組み込まれたAuto SRは別の仕組みで、正式提供は11月10日だった。

<!-- radar-visual:windows-small-vsr-models-source -->
[![同じ操作盤の一部を左右に並べた比較。右側では赤いボタンの下の小さな文字の輪郭が鮮明になっている](<https://commandline.microsoft.com/wp-content/uploads/2026/12/Figure2.png>)](<https://commandline.microsoft.com/wp-content/uploads/2026/12/Figure2.png>)

*赤いボタンの下の「Munich」と右下の「OT Network」に注目したい。左はカメラの入力、右は文字の輪郭を強調した結果で、文字認識の正答率を示すものではない。 画像出典：[Microsoft Applied Sciences Group](https://commandline.microsoft.com/small-models-real-time-frames-bringing-streaming-super-resolution-to-windows-11-pcs/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:windows-small-vsr-models-source -->

### ChatGPTの広告基盤を作ったエンジニアに聞く：検索の進め方はモデルが決め、回答は広告を待たない

<a id="radar-chatgpt-ad-stack-interview"></a>

- 出典：ByteByteGo
- 情報経路：Newsletter、ブログ
- エビデンス区分：取材調査
- 初出日：2026-12-14
- リンク：https://blog.bytebytego.com/p/how-openai-built-chatgpts-ad-stack
- 要約：ByteByteGoは12月14日、OpenAIのRitendra DattaとKarthik Gopalratnamへのインタビューを公開した。すでに運用しているChatGPTの広告システムを解説するもので、広告の提供開始を伝える記事ではない。システムは複数ターンの会話の状態を保持する。広告用に追加学習した言語モデルが、購買やサービス利用につながる意図があるか、いつ広告を検索するか、候補が合わなければ検索し直すかを判断する。クリック率などの予測には従来型のモデルを使い、オークションも専用の処理に任せる。

  広告選びは回答の生成と並行して走る。準備が間に合わない広告はそのターンに表示せず、回答を待たせない。候補になること、オークションで選ばれること、実際に表示されることは別なので、選ばれた広告でも間に合わなければ会話に出てこない。

## 深掘り

### LangSmithが一度きりのチャットを継続調査に変える仕組み

<a id="radar-langsmith-persistent-agent-design"></a>

- テーマ：構築と運用
- 出典：LangChain
- 情報経路：ブログ
- エビデンス区分：著者の説明
- 初出日：2026-12-14
- リンク：https://www.langchain.com/blog/how-we-rebuilt-langsmith-chat-into-a-persistent-agent
- 要約：LangChainの技術記事は、LangSmith ChatをEngineに統合し、単発の質問に答えるチャットで、エージェントの実行履歴を継続的に調べられるようにした経緯を説明する。特に参考になるのは、Slackでの権限の扱いだ。同じスレッドでも発言者ごとにエージェントとの会話を分け、データの取得にはその発言者の権限を使う。直前に別の人が使った権限は引き継がない。

  継続する仕事のすべてをモデルに任せる必要もない。しきい値を見るだけならアラートルールを使い、変化の意味を判断する必要があるときに定期チェックを設定する。定期ジョブは依頼者にひも付き、実行のたびに権限を確認し、終了条件を満たせば停止できる。LangChainは実際の利用を基にした61件のタスクで内部評価を行い、最終回答だけでなく、必要な操作が実際に行われたかも確かめた。

<!-- radar-visual:langsmith-persistent-agent-design-source -->
[![LangSmithまたはSlackからAsk Engineを経て、LangSmithのMCPサーバーがデータ権限を確認する流れ](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b20234490302890e5342a46_ask-engine-02-architecture.png>)](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b20234490302890e5342a46_ask-engine-02-architecture.png>)

*図の「as you」をたどると、Slackの発言者を本人のLangSmithアカウントに結び付け、右側のサービスで権限を確かめる流れが分かる。中央の会話ごとのサンドボックスには認証情報を置かない。 画像出典：[LangChain](https://www.langchain.com/blog/how-we-rebuilt-langsmith-chat-into-a-persistent-agent)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:langsmith-persistent-agent-design-source -->

### Agent loopからfactoryへ：並列作業で難しいのは、成果を一つにすること

<a id="radar-agent-loop-harness-factory"></a>

- テーマ：構築と運用
- 出典：Daily Dose of Data Science
- 情報経路：Newsletter、ブログ
- エビデンス区分：見解・推論
- 初出日：2026-12-14
- リンク：https://blog.dailydoseofds.com/p/agent-loop-vs-harness-vs-factory
- 要約：この記事はコーディングエージェントの仕組みを3層に分けている。loopは、モデルがツールを呼び、結果を見て次の手を決める反復。harnessは、一体のエージェントにツール、文脈、制約を組み合わせる仕組み。factoryは、並行する複数の作業の隔離、レビュー、統合を管理する仕組みだ。エージェントを複数動かすと同じファイルを同時に編集しうるし、各ブランチで通ったテストも、統合後に通るとは限らない。

  著者は、作業をGit worktreeで分離し、実装に関わっていない側が変更をレビューし、承認済みのブランチを一つずつマージすることを勧める。そのたびに統合したコードでテストをやり直し、チケットごとの実行記録を残す。既存の開発手法を複数のエージェントに当てはめた提案であり、新しいフレームワークでも、効果を定量的に示した結果でもない。
