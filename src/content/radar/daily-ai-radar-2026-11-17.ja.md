---
title: "AIレーダー日報：2026-11-17"
date: 2026-11-17
category: radar
cadence: daily
radarFormat: 2
lang: ja
draft: false
tags: []
description: "先端半導体の遠隔利用を巡る米国の規則、macOSの権限変更、Ask Mapsの地域別提供範囲。"
coverImage: /images/radar/daily-ai-radar-2026-11-17.ja-infographic.webp
---

補遺｜対象期間は日本時間の2026年11月16日12時から17日12時まで。深掘りは当日の新規ニュースと区別した。

## 今日の重要な変化

- [米国の新規則は計算資源の提供先とその最終親会社に着目](#radar-bis-remote-compute)
- [Macのエージェントには部分的な許可への対応が必要に](#radar-apple-mac-permissions)
- [Ask Mapsで旅程を組めても、予約枠を検索できる地域は限定](#radar-ask-maps-itinerary)

## 産業とガバナンス

### 米国、規制対象の先端半導体への遠隔アクセスにも輸出管理を適用

<a id="radar-bis-remote-compute"></a>

- 出典：BIS
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-16
- リンク：https://www.bis.gov/press-release/bis-issues-rule-addressing-remote-access-american-super-intelligence-technology
- 要約：米商務省産業安全保障局（BIS）は11月16日、19日発効予定の暫定最終規則を公表した。第744.24条はデータセンターの所在地を問わない。特定の先端半導体を輸出、再輸出、国内移転する時点で、施設が対象企業に直接・間接に基準を超える計算資源を提供中、または提供予定と認識している場合、原則として許可が必要になる。対象は自社または最終親会社がマカオかD:5国群に本社を置く企業だ。基準は単一または相互接続された施設での総処理性能（TPP）の合計が1,200万を超えることで、全てのクラウド利用を一律に禁じるものではない。

[規則本文と発効日](https://www.federalregister.gov/documents/2026/11/19/2026-23529/addressing-remote-access-to-advanced-semiconductors)（11月16日に閲覧可能となり、19日に正式掲載）。

### 外部4組織がモデルの訓練・社内利用の段階から評価に参加

<a id="radar-embedded-assessments"></a>

- 出典：OpenAI
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-16
- リンク：https://openai.com/index/our-first-phase-of-embedded-assessments
- 要約：OpenAIはApollo Research、METR、Transluce、Goodfireと契約した。第1段階では訓練中や社内利用中のモデルを対象にする。公開APIだけを試す場合と違い、評価者は調査に応じて一部のモデルのチェックポイント、訓練・評価データを参照し、担当者に事情を聞ける。各組織の課題も閲覧範囲も異なる。契約は調査の入口で、モデルが第三者評価に合格したという発表ではない。

### 米国の超大規模データセンター403施設の年間電力消費を推計

<a id="radar-harvard-data-center-scope"></a>

- 出典：Harvard T.H. Chan School of Public Health
- 情報経路：公式
- エビデンス区分：著者の研究
- 初出日：2026-11-16
- リンク：https://hsph.harvard.edu/news/hyperscale-data-centers-energy-consumption-carbon-emissions-newly-estimated-by-researchers/
- 要約：ハーバード大学の研究チームは衛星画像から米国の超大規模データセンター403施設を特定した。2024年5月から2025年4月の消費電力量は合計68～99テラワット時と推計している。幅があるのは設備の稼働率に複数の仮定を置いたためだ。施設には通常のクラウド処理、モデル訓練、オンラインサービスが混在する。全量をAI向けの消費電力とみなしたり、2026年の実測値として扱ったりはできない。

### 児童保護に向け、審査を受けた組織に画像の一次判定を無償提供

<a id="radar-safety-review-priority"></a>

- 出典：OpenAI
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-16
- リンク：https://openai.com/index/strengthening-online-child-safety
- 要約：OpenAIは審査を通過した組織に画像分類サービスを無償で提供する。児童保護に携わる担当者が、どの資料から確認すべきか判断するためのもので、AI生成の可能性も示す。人手が限られる組織でも確認の優先順位を付けやすくなる。分類結果は最終判断ではなく、全開発者が無条件で利用できるわけでもない。

## プロダクトと実際の導入

### Ask Mapsの旅程作成は提供地域全体へ、予約枠の検索は米国から

<a id="radar-ask-maps-itinerary"></a>

- 出典：Google
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-16
- リンク：https://blog.google/products-and-platforms/products/maps/ask-maps-holiday-travel-features-2026/
- 要約：GoogleはAndroidとiOSでAsk Mapsの更新を順次開始した。複数日にわたる旅行では訪問先を日別に並べて地図に番号を振り、出発時には渋滞や営業状況を確認できる。旅程作成と保存済みリストの検索はAsk Mapsの提供地域が対象だ。一方、出発前の経路情報や店舗のサイト・電話を通じた空き枠の確認は米国から始める。どの枠を予約するかは利用者が決める。

### macOS 27.3ベータ版、操作対象のアプリやフォルダを選んで許可

<a id="radar-apple-mac-permissions"></a>

- 出典：Apple Developer
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-16
- リンク：https://developer.apple.com/news/?id=oqng0zjk
- 要約：AppleはmacOS 27.3 beta 2で「デバイス制御とデータアクセス」を「System & App Protection Override」と「アクセシビリティ」に分けた。前者では操作対象のアプリを、これらとは別の「フルディスクアクセス」では対象フォルダを絞れる。毎回確認する設定も選べる。デスクトップエージェントには、一部だけ許可された場合への対応が求められる。新たに許可を求める際の変更で、既存の許可は引き続き有効だ。

### MRIの申請で、医師と事前承認の担当者は何を確認するのか

<a id="radar-mri-review"></a>

- 出典：OpenAI
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-16
- リンク：https://openai.com/index/advancing-computer-use-for-healthcare-teams
- 要約：OpenAIが架空の診療記録を使ったデモでは、患者からのメッセージが二つの確認作業につながる。エージェントは電子カルテから過去の検査や理学療法の記録を引き出し、検査オーダー、診療記録、返信の下書きを医師に回す。さらに保険者のポータルで事前承認の申請書を作り、担当者に確認を求める。同じ記録を使っても確認の責任は異なる。実際の承認率はこのデモからは分からない。

同日の[製品発表](https://openai.com/index/more-ways-to-move-care-forward-with-chatgpt-for-healthcare/)は臨床情報検索の改善と20を超える新規プラグインも紹介した。全ての業務が病院で稼働済みという意味ではない。

## 能力とエビデンス

### 試行に参加した科学者の68%がChatGPTで構想を練った。問いを出したのは誰か

<a id="radar-research-ideation"></a>

- 出典：OpenAI Economic Research
- 情報経路：公式
- エビデンス区分：著者の研究
- 初出日：2026-11-16
- リンク：https://openai.com/index/science-at-the-frontier
- 要約：OpenAIは夏の試行に参加した科学者1,819人の研究関連メッセージ58万件超を自動分類した。科学者の68%がChatGPTを研究の構想に使ったことがある。一方、構想に関するメッセージに絞ると、36%は自分の案を磨く依頼で、23%は研究の問いを提案してほしいという依頼だった。前者の母数は人、後の二つはメッセージだ。研究の問いの大半をモデルが考えたとは言えない。

同日の[研究者向けプログラム発表](https://openai.com/index/expanding-chatgpt-for-academic-researchers/)では、11月23日に新たに5万件の募集を始める予定だ。1件につき申請者と共同研究者2人までにPlusを提供する。最大15万人という数字は今回の定員で、上記の研究の標本数とは異なる。

### 動画を一時停止すると見失うもの：FLUX 3と音の役割

<a id="radar-flux-three-signals"></a>

- 出典：Latent.Space／Black Forest Labs
- 情報経路：ポッドキャスト
- エビデンス区分：見解・推論
- 初出日：2026-11-16
- リンク：https://latent.space/p/bfl
- 要約：投げられたボールの位置は写真から、軌道は映像から読み取れる。画角の外で何かに当たった瞬間は、音から推測できる。Black Forest Labsの開発者は、FLUX 3で画像・動画・音声を一緒に学習する狙いをこう説明した。映像を評価するなら、カメラが人物の背後に回ったときに、髪型や動きが前の場面とつながるかにも注目したい。これは対談に基づく見方で、モデルが物理法則を理解した証拠ではない。

<!-- radar-visual:flux-horse -->
[![草原を駆ける灰色の馬を捉えた連続する3コマ](<https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/349354cd-819f-4893-a1cf-c7bae8662f05/flux3-strip.jpg>)](<https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/349354cd-819f-4893-a1cf-c7bae8662f05/flux3-strip.jpg>)

*左から右へ、馬が脚を伸ばしては引きつける様子を追える。ただし静止画だけでは、ひづめの音が着地の瞬間と重なるかどうかは分からない。 画像出典：[Latent.Space / Black Forest Labs](https://latent.space/p/bfl)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:flux-horse -->

## 構築と運用

### LLM 0.37.3：ログの配列に引用符が付いた理由

<a id="radar-sqlite-array-log"></a>

- 出典：Simon Willison
- 情報経路：ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-16
- リンク：https://simonwillison.net/2026/Nov/16/llm/
- 要約：Simon WillisonはHomebrew版で生じたログの互換性問題をLLM 0.37.3で修正した。SQLiteが3.54.0から3.54.1になると、サブクエリが返すJSON配列はSQLのテキストとして扱われる。外側でオブジェクトを作ると値が配列 `[1]` から文字列 `"[1]"` に変わる。著者はサブクエリの結果をまず `json()` で解釈してから外側の関数に渡す方法を示した。ログの書き込みが成功したかだけでは型の変化を見落とす。

### モデルを替えるとき、企業は何を持ち出せるか

<a id="radar-nadella-agent-portability"></a>

- 出典：Gergely Orosz／The Pragmatic Engineer
- 情報経路：ポッドキャスト
- エビデンス区分：見解・推論
- 初出日：2026-11-16
- リンク：https://newsletter.pragmaticengineer.com/p/software-engineering-after-code-becomes
- 要約：Gergely Oroszのインタビューで、サティア・ナデラは特定のベンダーへの依存を避けるため、モデル、エージェントの実行基盤、長期記憶を切り離すよう勧めた。移行を想定すると、モデルを替えても過去の作業記録を読めるか、ツールの利用規則は引き続き機能するかという問いになる。これは発言を設計に引き寄せた例で、移行費用を比較した実験ではない。

## 深掘り

### Instacartの検索を再読する：同じタグをキャッシュと学習に使う理由

<a id="radar-instacart-query-cache"></a>

- テーマ：構築と運用
- 出典：ByteByteGo
- 情報経路：Newsletter
- エビデンス区分：著者の説明
- 初出日：2026-11-16
- リンク：https://blog.bytebytego.com/p/how-instacart-uses-llms-to-make-people
- 要約：ByteByteGoは11月16日、Instacartが2025年11月13日に公表した設計を、曖昧な検索語で解説した。「verdant machine」は文字だけなら機械に見えるが、商品カタログや購買履歴を加味するとスムージーを指す。オフラインで生成してカタログと照合したタグは、よくある検索のキャッシュになる。同時に、キャッシュにない検索を処理する小型モデルの訓練にも使う。今回注目したのはデータの二つの使い道で、今週の新機能ではない。

<!-- radar-visual:instacart-tagging -->
[![オフラインで生成した検索タグをキャッシュとリアルタイムモデルの学習に振り分ける図](<https://substack-post-media.s3.amazonaws.com/public/images/a9de85e3-e787-4ccd-91ea-21c55cf6c9be_3100x2022.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/a9de85e3-e787-4ccd-91ea-21c55cf6c9be_3100x2022.png>)

*左の青いタグ群から、黄色のキャッシュと下のモデル学習へ線が分かれる。検索時に赤い矢印をたどってモデルを呼ぶのは、キャッシュにヒットしなかった場合だけだ。 画像出典：[ByteByteGo](https://blog.bytebytego.com/p/how-instacart-uses-llms-to-make-people)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:instacart-tagging -->
