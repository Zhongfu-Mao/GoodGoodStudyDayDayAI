---
title: "AIレーダー日報：2026-12-08"
date: 2026-12-08
category: radar
cadence: daily
radarFormat: 2
lang: ja
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-08.ja.mp3
audioDuration: 1177
audioSize: 9416873
audioNotice: 本号の音声は、確定した日本語原稿をもとにNotebookLMで生成しました。
coverImage: /images/radar/daily-ai-radar-2026-12-08.ja-infographic.webp
plainSummary: "MetaがEUの成人にMuseを提供開始。CBSはNVIDIAのMellanox買収時の約束と中国での高速通信網の利用を取材した。DoorDashの漏えいでは、約2億7400万件のメールアドレスが第三者のデータベースに登録された。"
tags: []
---

対象期間：2026-12-07 12:00から2026-12-08 12:00まで（日本時間、始点を含まず、終点を含む）。

## 今日の重要な変化

- [MetaがEUの成人にMuseを提供開始。旅行の手配などを任せられるが、メール送信や支払いには本人の承認が要る。](#radar-meta-muse-eu)
- [CBSがNVIDIAのMellanox買収時の約束を取材。輸出規制の影響を考えるには、チップだけでなく、それをつなぐネットワークにも目を向ける必要がある。](#radar-nvidia-mellanox-cbs)
- [DoorDashの情報漏えいで、第三者のデータベースに約2億7400万件の異なるメールアドレスが登録された。新たな漏えいが起きたわけではない。](#radar-doordash-breach-disclosure)

## プロダクトと実際の導入

### Metaの個人向けAIエージェントMuse、EUの18歳以上に提供開始

<a id="radar-meta-muse-eu"></a>

- 出典：Meta Newsroom
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-07
- リンク：https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/
- 要約：Metaは、EUの18歳以上がiOS、Android、ウェブでMuseを使えるようになったと発表した。WhatsAppでもやり取りできる。利用者が連携を許可したサービスを使って旅行の準備や買い物リストの整理ができ、アプリを閉じた後も作業を続ける。メール送信や支払いなどの重要な操作は、実行前に本人の承認を求めるという。対応するサービスには各国共通のものと、地域ごとの提携先がある。日常的な機能の大半は無料で、有料プランもある。MetaのAIグラスへの対応は、今後数カ月の予定だ。

### Cohereが文字起こしモデルを2サイズで公開、単語ごとの時刻を付与

<a id="radar-cohere-transcribe-2"></a>

- 出典：Cohere
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-07
- リンク：https://cohere.com/blog/transcribe-2
- 要約：CohereはTranscribe 2（20億パラメーター）とTranscribe 2 Nano（4億5000万パラメーター）の重みをApache 2.0で公開した。両モデルとも標準中国語や日本語を含む14言語に対応し、言語の自動判定と単語単位のタイムスタンプを備える。口ごもりや言葉の繰り返しを残す逐語モードと、それらを除く整文モードを切り替えられる。時刻があれば、字幕や文字起こしから元の音声に戻りやすい。モデル自体にストリーミング機能はなく、[Simon Willisonのデモ](https://simonwillison.net/2026/Dec/7/transcribe-2/)は話し手が一息つくたびに、長くなっていく音声区間を繰り返し文字に起こす。表示されたばかりの文言は後で変わることがある。

<!-- radar-visual:cohere-transcribe-long-form-throughput -->
[![H100を1基使い長時間音声を処理したときのスループット。Transcribe 2 Nanoは8,120 RTFx、Transcribe 2は4,310 RTFx。](<https://cdn.sanity.io/images/rjtqmwfu/web3-prod/11638e830e0c08093addca625307621b5ea93229-3140x1444.png?auto=format&fit=max&q=80&w=800>)](<https://cdn.sanity.io/images/rjtqmwfu/web3-prod/11638e830e0c08093addca625307621b5ea93229-3140x1444.png?auto=format&fit=max&q=80&w=800>)

*横棒が長いほど1秒間に処理できる音声の合計時間が長く、個々の字幕が早く出るという意味ではありません。CohereはH100を1基使った長時間音声のテストで、自社モデルには公式のvLLMイメージを、他社モデルには本家のvLLM 0.33を使いました。 画像出典：[Cohere / Transcribe 2, Fig. 12](https://cohere.com/blog/transcribe-2)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:cohere-transcribe-long-form-throughput -->

### InstinctがDoorDashに対応、注文内容・合計額・配達先を確認して発注

<a id="radar-instinct-doordash"></a>

- 出典：Instinct / Noah Shinn
- 情報経路：X
- エビデンス区分：公式発表
- 初出日：2026-12-07
- リンク：https://x.com/noahrshinn/status/2130037682730590613
- 要約：InstinctのCEO、Noah Shinn氏は、DoorDashへの注文機能を同日から全Instinctユーザーに提供したと発表した。DoorDashのアカウントを連携し、メッセージで頼むと、飲食店やスーパー、小売店の商品をカートに入れられる。例えば買い物リストのスクリーンショットも使えるという。同氏によると、発注前には注文内容、合計額、配達先を利用者に確認する。「全ユーザー」はInstinct側の対象を指し、DoorDashの対応地域は発表で示していない。

## 産業とガバナンス

### 続報｜CBS、NVIDIAのMellanox買収時の約束と高速ネットワークの供給を取材

<a id="radar-nvidia-mellanox-cbs"></a>

- 出典：CBS News
- 情報経路：報道
- エビデンス区分：取材調査
- 初出日：2026-12-07
- リンク：https://www.cbsnews.com/news/nvidia-secret-agreement-china-jensen-huang/
- 要約：CBSは中国の企業・政府の文書を調べ、NVIDIAの法務責任者Tim Teter氏が米議会の聴取で述べた内容を引用した。報道によると、NVIDIAは2020年にMellanox買収の承認を得る際、関連する重要技術を米国へ移さないと約束した。CBSが挙げた過去の中国企業の事例には、Mellanoxの高速ネットワークでH800をつないだ計算設備がある。設備全体の能力にはチップだけでなく、接続の速さも関わる。公開文書では米国の規制発効前と発効後のどちらにチップが中国向けに売られたのかは特定できない。NVIDIAは輸出規制を守ってきたと説明している。新たに出たのは当時の約束と機器の利用実態に関する報道で、違反の認定ではない。

### DoorDashの情報漏えい、第三者がメールアドレス約2億7400万件を登録

<a id="radar-doordash-breach-disclosure"></a>

- 出典：Have I Been Pwned
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-07
- リンク：https://haveibeenpwned.com/Breach/DoorDash2026
- 要約：漏えい情報の検索サービスHave I Been Pwnedは12月7日、この事案について重複を除いた273,905,108件のメールアドレスを登録した。人数ではなく、すべての記録に住所が含まれるわけでもない。同サービスは発生日を10月22日としている。[DoorDashの告知](https://help.doordash.com/en-us/consumers/article/november-2026-security-incident)によると、不正アクセスを把握したのは11月で、調査では攻撃者が自動化されたAIツールを使ったとみている。同社は、影響の大半は連絡先情報で、パスワードや完全な銀行口座情報、決済カード情報にはアクセスされていないと説明する。配達を知らせるSMSに自分の名前や住所があっても、それだけで本物とは判断せず、不審ならアプリから確認したい。

### TeslaとSpaceX、評価額などで折り合わず経営統合の協議を終了

<a id="radar-tesla-spacex-talks"></a>

- 出典：Tesla / SEC EDGAR
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-07
- リンク：https://www.sec.gov/Archives/edgar/data/1318605/000162828026077532/tsla-20261207.htm
- 要約：Teslaは米証券取引委員会に提出した8-Kで、両社の特別委員会が企業価値の評価額を含む条件で合意できず、経営統合の協議を打ち切ったと明らかにした。Teslaは自社の特別委員会を解散し、同委員会のアドバイザーとの契約も終了した。交渉中の案件についての開示であり、締結済みの契約を撤回したわけではない。ほかの協業案件の変更について、この書類は明らかにしていない。

### DatologyAIがシリーズBで1億ドル、学習データを選別する事業を拡大へ

<a id="radar-datologyai-series-b"></a>

- 出典：DatologyAI / PR Newswire
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-07
- リンク：https://www.prnewswire.com/news-releases/datologyai-raises-100m-series-b-at-a-1b-valuation-to-help-every-business-build-and-own-intelligence-powered-by-its-own-data-302958381.html
- 要約：DatologyAIはシリーズBで1億ドルを調達し、評価額が10億ドルになったと発表した。Bain Capital VenturesとNew Enterprise Associatesが共同で主導した。調達資金で研究、開発、営業などの体制を拡充し、世界で顧客への導入を進める計画だ。同社が手がけるのは汎用モデルのAPIではなく、企業の自社データや許諾を得た資料、公開資料から、特定の仕事に使う学習データを選別するサービスだ。重複を除き、用途に合う資料を選ぶことなどが含まれる。出資したHudson River Tradingは既存顧客でもあるという。データ選別がどの程度有効かは、資金調達の発表だけでは分からない。

## 構築と運用

### 続報｜datasette-llm 0.3a0、用途別のモデルを管理者が設定可能に

<a id="radar-datasette-llm-03a0"></a>

- 出典：Datasette
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-12-07
- リンク：https://github.com/datasette/datasette-llm/releases/tag/0.3a0
- 要約：前の0.2a0ではDatasetteを入れた環境でLLMのCLIが動くようになった。今回の0.3a0も正式版前のリリースで、変わったのはアプリで使うモデルの決め方だ。`manage-llm-models` 権限を持つ人は `/-/llm` で用途ごとの既定モデルを選び、利用できるモデルを制限し、誰が何を変更したかを確認できる。画面での設定はDatasetteの内部データベースに保存されるが、`datasette.yaml` と競合する場合はファイル側が優先される。日々の調整を管理画面に任せても、運用側には設定ファイルで方針を決める手段が残る。

### OpenUIのVue向けパッケージが1.3.0に、React版と描画基盤を共通化

<a id="radar-openui-vue-lang-130"></a>

- 出典：OpenUI / Thesys
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-12-07
- リンク：https://github.com/thesysdev/openui/releases/tag/%40openuidev/vue-lang%401.3.0
- 要約：`@openuidev/vue-lang` 1.3.0では、`lang-core` の共通ランタイムで画面を描画する。Vue版でもReact版と同じように、状態管理、データの読み書き、アクションの計画、フォーム検証、構造化されたエラー通知を使える。要素でエラーが起きた場合は直前の正常な表示を保持できる。`lang-core` を直接使うアプリではそちらも1.3に上げる必要があり、ストリーミング応答にルート要素が現れるまでは描画しない。新しいコンポーネントライブラリのオブジェクトを渡すと新規メッセージ扱いとなり、状態が初期化され、クエリも再実行される。変更が不要なら同じオブジェクトを使い回したい。

## 深掘り

### 制約付きデコードでJSONの形を守っても、中身の正しさは保証できない

<a id="radar-dailydose-constrained-decoding"></a>

- テーマ：構築と運用
- 出典：Daily Dose of Data Science / Avi Chawla
- 情報経路：Newsletter
- エビデンス区分：見解・推論
- 初出日：2026-12-07
- リンク：https://blog.dailydoseofds.com/p/how-constrained-decoding-works
- 要約：この解説は、問い合わせチケットの状態を例に制約付きデコードの仕組みを説明する。推論サーバーはトークンを一つ生成するたび、そこまでの文字列に応じて文法の状態を更新する。次に選ぶと文法に違反するトークンをソフトマックスの前に除外し、残った候補からモデルのスコアに沿って選ぶ。モデルの重みを変えたり、壊れたJSONを後から直したりする必要はない。同じトークナイザーと文法ならコンパイル結果は共有できるが、文法の照合器と生成途中の状態はリクエストごとに持つ。

  導入時は初回のコンパイルとキャッシュを再利用できる場合の遅延を分けて測れる。さらに、形式の検証と業務上の確認は別にする。`closed` が有効な値でも、実際のチケットは未解決かもしれない。アプリ側で実際の状態を確認し、出力の途切れや回答拒否にも備え、判断材料が足りなければ「不明」を返せるようにしておく。既存技術の解説であり、vLLMの新機能や性能の実測結果ではない。

<!-- radar-visual:json-decoding-allowed-status -->
[![通常のデコードでは候補が四つ。制約付きではmaybeとdoneを除き、openとclosedの確率が0.58と0.42になる。](<https://substackcdn.com/image/fetch/$s_!7pr7!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe969104c-4cfd-4329-a148-f4af3fbae069_2048x2048.jpeg>)](<https://substackcdn.com/image/fetch/$s_!7pr7!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe969104c-4cfd-4329-a148-f4af3fbae069_2048x2048.jpeg>)

*右側では形式に合わない二つの値を除き、残った確率の比を保ったまま合計を1に戻します。許可された値のclosedを選んでも、チケットが実際に閉じたかどうかは業務システムでの確認が必要です。 画像出典：[Avi Chawla / Daily Dose of Data Science](https://blog.dailydoseofds.com/p/how-constrained-decoding-works)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:json-decoding-allowed-status -->

### AIをチームで使うなら、まず「良い記録」の基準をそろえる

<a id="radar-every-ai-adoption"></a>

- テーマ：プロダクトと実際の導入
- 出典：Every / Natalia Quintero
- 情報経路：Newsletter、ブログ
- エビデンス区分：見解・推論
- 初出日：2026-12-07
- リンク：https://every.to/p/the-secrets-to-getting-your-company-to-adopt-ai
- 要約：重複する自動化を洗い出しても、部署によって「完了」の意味が違えば、どの結果を採用すべきか決められない。Natalia Quintero氏が支援した人材紹介会社は、まず何を良い記録とするかで合意し、記録の取り方をそろえるための土台を作った。同氏は、AIを積極的に使う人と、使い慣れていなかったりリスクに慎重だったりする人を組ませることも勧める。例えば、完成してからコンプライアンス担当者に承認を求めるのではなく、設計から加わってもらう。

  試すなら、全員が目を通した記録を一つ選び、何を必ず残すか、何が欠けたら差し戻すかを決める。人が書いたものもAIが作ったものも同じ基準で確かめてから、対象を広げるか判断できる。記事はコンサルティングの経験に基づくもので、対照実験ではない。連載はJiraの提供で、Everyによると編集への関与はなかった。

<!-- radar-visual:every-sharing-ai-skills -->
[![一人だけがこつを知る状態、一人が周囲に伝える状態、全員が互いに共有する状態を三段の点と線で示した図。](<https://every.to/_next/image?url=https%3A%2F%2Fd24ovhgu8s7341.cloudfront.net%2Fuploads%2Feditor%2Fpost%2F4645%2Foptimized_42c8c502-7c06-4001-aafb-8131aa24d1f0.png&w=1200&q=75>)](<https://every.to/_next/image?url=https%3A%2F%2Fd24ovhgu8s7341.cloudfront.net%2Fuploads%2Feditor%2Fpost%2F4645%2Foptimized_42c8c502-7c06-4001-aafb-8131aa24d1f0.png&w=1200&q=75>)

*中段では一人から線が伸び、下段では誰もが自分のやり方を共有しています。同じ記録を使って互いの方法を試すと、何を省いてはいけないかについての認識のずれが見えてきます。 画像出典：[Every / Natalia Quintero](https://every.to/p/the-secrets-to-getting-your-company-to-adopt-ai)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:every-sharing-ai-skills -->

### 患者1人につき1バッチ、細胞治療の製造をどう自動化するか

<a id="radar-latent-multiply"></a>

- テーマ：プロダクトと実際の導入
- 出典：Latent Space / Multiply Labs
- 情報経路：ポッドキャスト、Newsletter
- エビデンス区分：見解・推論
- 初出日：2026-12-07
- リンク：https://latent.space/p/multiply/
- 要約：Multiply Labs共同創業者兼CEOのFred Parietti氏が、患者ごとに作る細胞治療の製造について語った。1人分が1バッチなので、患者の材料を一つにまとめて大量生産するのではなく、別々のバッチを並行して処理する。同氏の説明では、繰り返しの多い主工程は固定式の専用機に任せ、平坦な工場内での資材の運搬や工程間の受け渡しは車輪付きの双腕ロボットが担う。予測できる動作はルールで制御し、ルールにしづらい一部の例外にだけ模倣学習を使うという。

  他の工場にも応用できるのは、どこを専用機で速く処理し、どこに柔軟な受け渡しが必要で、どの作業なら学習させる価値があるか、という切り分けだ。同氏はバッチ数や利用量に応じた課金にも触れた。製造費を下げられたとしても、その分が患者に還元されるかは製薬会社の価格設定などに左右される。患者の支払額が下がったことを示すインタビューではない。
