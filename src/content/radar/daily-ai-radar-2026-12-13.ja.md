---
title: "AIレーダー日報：2026-12-13"
date: 2026-12-13
category: radar
cadence: daily
radarFormat: 2
lang: ja
plainSummary: "米著作権局長の任命手続きが変更された。OpenAIが加えた数学原稿12本のうち、一部の形式化資料が独立検証された。元AI安全担当者2人が研究開発に待機期間を提言。"
coverImage: /images/radar/daily-ai-radar-2026-12-13.ja-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-13.ja-98f0df97ee06edf5ea1ffd0b580499a5a97fe168904a3b484446477f17c1ebe7.mp3
audioDuration: 1148
audioSize: 9183861
audioNotice: 音声は本号の日本語本文をもとにNotebookLMが生成しました。
draft: false
tags: []
---

補刊の対象期間：2026-12-12 12:00〜2026-12-13 12:00（日本時間。開始時刻は含まず、終了時刻は含む）。

## 今日の重要な変化

- [米国の歳出法が著作権局長の任命手続きを変更した。AIの学習に著作物を使うことが侵害に当たるかは、この法律で決まったわけではない。](#radar-us-copyright-register-hr1520)
- [AnthropicとOpenAIで安全性を担当していた2人が、法制化を働きかける理由を語った。論点の一つは、重みを変えたモデルをいつから次世代のモデル開発に使ってよいかだ。](#radar-encode-research-pacing)
- [OpenAIが数学の原稿12本を追加。MITの数学者による独立検証では二つの分野の形式化資料、計2,008モジュールが再検査を通った。全原稿の検証ではない。](#radar-openai-math-verification-scope)

## 産業とガバナンス

### 米歳出法で著作権局長の任命手続きを変更、AI学習の著作権問題は別

<a id="radar-us-copyright-register-hr1520"></a>

- 出典：The White House / U.S. Copyright Office / U.S. Congress
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-12
- リンク：https://www.whitehouse.gov/briefings-statements/2026/12/congressional-bill-h-r-1520-signed-into-law/
- 要約：ホワイトハウスは、トランプ大統領が12月12日にH.R. 1520へ署名したと発表した。[米著作権局の立法記録](https://www.copyright.gov/legislation/)によると、同法211条は下院が可決したH.R. 10204の条文を法律に取り込んだ。[その条文](https://www.govinfo.gov/content/pkg/BILLS-119hr10204eh/xhtml/BILLS-119hr10204eh.html)は、著作権局長の任命を議会図書館長による任命から、大統領による任命と上院の同意を要する手続きに変え、著作権局と議会図書館との指揮監督関係も改める。人事と組織の変更であり、モデルの学習に著作物を用いることの適法性を直接決めるものではない。個別の争点では適用法、事実関係、裁判所の判断を区別する必要がある。

### AnthropicとOpenAIの元安全担当者がEncodeに参加、モデルを研究開発に使うまでに待機期間を設けるよう提言

<a id="radar-encode-research-pacing"></a>

- 出典：TechCrunch / Rebecca Bellan
- 情報経路：報道
- エビデンス区分：取材調査
- 初出日：2026-12-12
- リンク：https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/
- 要約：Anthropicで安全性を担当していたGavin Weinberg氏と、OpenAIで同じ分野に携わったJasmine Wang氏が、非営利団体Encodeに加わって立法に技術面から助言する理由をTechCrunchに語った。各社がAIを使って次世代モデルの開発を急ぐなか、たとえ1社がペースを落としても、競合他社の動きまでは制約できないという懸念がある。

  Encodeが成立を後押しするカリフォルニア州の法案「SB 27」は、最先端モデルの重みを最後に変更してから、そのモデルを先端AIの研究開発に使うまでに一定の期間を置くよう求める。取材時点で期間の長さは未定だ。一般公開を遅らせる話とは違う。社内でしか使わないモデルでも、次の開発を加速できるからだ。OpenAIは、経営陣が最先端モデルの訓練を過去に2度中断したほか、GPT-6.1 Astraが安全基準を満たさず公開を延期したこともあると答えた。こうした社内の判断と、法案が義務付けようとしている待機期間は別のものだ。

## 能力とエビデンス

### OpenAIが数学の原稿12本を追加、どの主張に形式化の資料があるか

<a id="radar-openai-math-verification-scope"></a>

- 出典：OpenAI / math
- 情報経路：GitHub
- エビデンス区分：著者の研究
- 初出日：2026-12-12
- リンク：https://github.com/openai/math/pull/8
- 要約：OpenAIは数学リポジトリで変更第8号を取り込み、名称を公表していない社内モデルが作った原稿を3組、計12本追加した。abc予想、シャヌエル予想、デデキントゼータ関数の拡張リーマン予想などを扱う。原稿の日付は12月11日。12日に公開リポジトリへ取り込まれた版には、原稿や補足資料とともに検証範囲の説明がある。

  新しい3組のうち一部の命題について、Lean Comparatorで照合する課題を27件追加した。1件は特定の主張に対応し、論文全体とは限らない。例えば[第384組の説明](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/docs/384.md)で、形式化した命題がどの数体や零点を対象にするか確認できる。今回の変更をまとめる際にはLeanとComparatorを実行していないと明記しており、課題数を検証済み・査読済みの成果数と見なすことはできない。

  同じ日、[MITの数学者Andrew Sutherland氏が独立検証の記録](https://math.mit.edu/~drew/erh/index.html)を公開した。同じコミットの形式化資料を再ビルドして確認したところ、拡張リーマン予想に関連する1,081とabc予想に関連する927の計2,008モジュールが再検査を通過した。検査したのは課題ファイルに書かれた命題と提出された形式的な証明だ。論文中の主張がその命題と完全に対応するか、ほかの原稿の主張が成り立つかは別に確かめる必要がある。

### 大規模言語モデルの設計をたどる：論文で引用された技術と、よく似た設計の違い

<a id="radar-raschka-architecture-lineage"></a>

- 出典：Sebastian Raschka / Ahead of AI
- 情報経路：Newsletter、ブログ
- エビデンス区分：著者の研究
- 初出日：2026-12-12
- リンク：https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on
- 要約：Sebastian Raschka氏は、米中の研究チームが互いの設計をどう取り入れたかを部品ごとに整理した。一例が回転位置埋め込み（RoPE）だ。トークンの位置に応じてクエリとキーのベクトルを回転させ、二つのトークンの相対距離を注意スコアに反映する。初代LLaMAの論文は、この手法を提案したRoFormerを明示的に引用している。逆に、XiaomiのMiMo-V2-Flashはスライディングウィンドウ注意機構の説明で米国の研究チームのLongformerを引用した。

  直接のつながりを確認できない例もある。PrimerとKimi Linearはともにクエリ、キー、バリューに短い畳み込みを使うが、Kimi Linearの著者がここで引用したのはGated DeltaNetだ。実装の類似だけでPrimerからKimi Linearに直接伝わったとは言えない。年表の対象は公開された設計で、多くの研究所が非公開とする訓練手法は扱っていない。

<!-- radar-visual:raschka-architecture-lineage -->
[![米中のモデル設計の年表。左が米国、右が中国のチームで、実線の矢印と点線で根拠を区別](<https://substack-post-media.s3.amazonaws.com/public/images/a8592ecc-e30b-4597-b341-5c0dca72be6e_4000x3520.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/a8592ecc-e30b-4597-b341-5c0dca72be6e_4000x3520.png>)

*上部の赤い実線を右のRoFormerから左のLLaMAへたどると、RoPEの引用関係が分かる。PrimerとKimi Linearを結ぶ点線は設計の類似だけを表す。 画像出典：[Sebastian Raschka, Ahead of AI, Figure 1](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:raschka-architecture-lineage -->

## 構築と運用

### LangChainの社内エージェント、依頼の解き方が決まっているかでモデルを選択

<a id="radar-langchain-robin-routing"></a>

- 出典：LangChain / Sydney Runkle, Daniel Shea, Harrison Chase
- 情報経路：ブログ
- エビデンス区分：著者の実測
- 初出日：2026-12-12
- リンク：https://www.langchain.com/blog/second-frontier-of-intelligence
- 要約：「先週の登録者数を日別にまとめて」と「先週、登録者数が減った理由を調べて」は、同じデータを使っても後者には原因の探索が要る。LangChainは社内エージェントRobinに人が依頼した658件の会話を振り返った。不具合修正か機能開発かでは差が見えにくかったが、解き方が決まっていない依頼で比べるとClaude Opus 5.5は利用者による軌道修正が少なかった。

  そこで会話の最初のメッセージだけをJevが判定し、約7割を推論量が中のGPT-6.1 Sol、3割を高に設定したOpusに振り分けた。全件をOpusで処理する場合に比べ、本番の1会話当たり平均費用は振り分け分を含めて1.94ドルから1.13ドルへ約42%下がった。完了度、利用者の手直し、コードのマージに目立った悪化はないが、マージされたコードの品質までは測っていない。

<!-- radar-visual:langchain-robin-routing-source -->
[![Jevが初回メッセージから未知の答えを探す必要があるか、既知の手順を超えるかを判定し、OpusかSolへ振り分ける図](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d91c4ba700721d7627afb_6b1d90926c97b3c603870140_fig5-router.png>)](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d91c4ba700721d7627afb_6b1d90926c97b3c603870140_fig5-router.png>)

*二つとも「はい」のときだけOpusに送り、片方でも「いいえ」ならSolを使う。判定は会話の最初の1回だけだ。 画像出典：[LangChain / Robin](https://www.langchain.com/blog/second-frontier-of-intelligence)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:langchain-robin-routing-source -->

### 続報｜DatasetteにBlueskyでログイン、データへのアクセス権は別途設定

<a id="radar-datasette-atproto-identity"></a>

- 出典：Datasette / Simon Willison
- 情報経路：GitHub、ブログ
- エビデンス区分：プロジェクト説明
- 初出日：2026-12-12
- リンク：https://github.com/datasette/datasette-auth-atproto/releases/tag/0.1
- 要約：Datasette向けの認証プラグイン「datasette-auth-atproto」0.1が公開された。利用者はBlueskyなどAT Protocol対応サービスのハンドル名か識別子を入力し、アカウントの提供元でログインを承認する。管理者が事前に外部サービスの管理画面でOAuthアプリを登録する必要はない。ただし本番環境では、認可サーバーから標準のHTTPSポートを通じてサイトのクライアントメタデータを取得できる必要がある。

  チームでデータ分析サイトを共有する場合、「誰がログインしたか」と「どのテーブルを閲覧できるか」は別の問題だ。[このバージョンの説明](https://github.com/datasette/datasette-auth-atproto/tree/0.1)によると、プラグインは本人確認後にアクセストークンを破棄する。アクセス規則には、変更できるハンドル名ではなく、アカウント固有の識別子DIDを使う。導入するだけでは、公開されていたデータは非公開にならない。

## 深掘り

### エージェントにウェブの不具合を調べさせるなら、ブラウザーとデータベースのどちらを先につなぐか

<a id="radar-bytebytego-mcp-boundaries"></a>

- テーマ：構築と運用
- 出典：ByteByteGo
- 情報経路：Newsletter
- エビデンス区分：見解・推論
- 初出日：2026-12-12
- リンク：https://blog.bytebytego.com/p/ep236-9-popular-mcp-servers-every
- 要約：ByteByteGoは九つのMCPサーバーを、ブラウザーとウェブ、コードとファイル、文書とデザイン、本番環境とデータの4組に分けた。例えば「保存を押しても反応がない」ときは、まずPlaywrightでクリック操作を再現し、Chrome DevToolsでリクエストが送信されたかを見る。ブラウザーからリクエストが出ていなければ、最初から本番データベースへのアクセスを許可せず、フロントエンドのコードから調べられる。

  これは分類図を使って考えた調査手順の一例だ。図は各ツールの用途を示すもので、成功率を比べたり、チームが付与すべき読み書きの権限を決めたりするものではない。

<!-- radar-visual:bytebytego-mcp-boundaries -->
[![九つのMCPサーバーを用途別に4組に分け、左上にはPlaywrightとChrome DevToolsを並べた図](<https://substack-post-media.s3.amazonaws.com/public/images/c16da429-0988-47ba-81ba-b0391d845c4b_1695x2048.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/c16da429-0988-47ba-81ba-b0391d845c4b_1695x2048.png>)

*左上の2枚は操作と観察を分けている。Playwrightで利用者の操作を再現し、Chrome DevToolsでブラウザーが送ったリクエストを調べられる。 画像出典：[ByteByteGo, EP236](https://blog.bytebytego.com/p/ep236-9-popular-mcp-servers-every)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:bytebytego-mcp-boundaries -->

### AI動画を一度生成する費用と、納品できる映像に仕上げる費用はどう違うか

<a id="radar-lukefan-cost-of-retakes"></a>

- テーマ：プロダクトと実際の導入
- 出典：老范讲故事
- 情報経路：ブログ
- エビデンス区分：見解・推論
- 初出日：2026-12-13
- リンク：https://lukefan.com/2026/12/13/paid-ai-accounts-compute-gap-ai-anxiety/
- 要約：「老范讲故事」は学生の課題を例に、動画生成の秒単価が決まっていても、一つのカットを仕上げる費用は決まらないと指摘する。登場人物が立ち上がって窓辺まで歩く途中で、服の色が変わってしまった。学生は気づいたが、後のカットに使うクレジットを残すため、立ち上がる動作を省いて窓の外の映像に切り替えたという。

  契約プランを比べるなら、採用したカットごとに総消費クレジット、やり直した回数、人の手で修正した時間を合わせて記録するとよい。完成品だけでは失敗した試行や予算のために諦めたカットは見えない。筆者が紹介した一例であり、学生の平均支出や高額プランの学習効果を示すデータではない。

### 無人タクシーの乗り間違いと忘れ物、運転手に代わって誰が気付くか

<a id="radar-rivian-d2-design"></a>

- テーマ：プロダクトと実際の導入
- 出典：TechCrunch / Tim De Chant
- 情報経路：報道
- エビデンス区分：見解・推論
- 初出日：2026-12-12
- リンク：https://techcrunch.com/2026/12/12/can-rivians-adventurous-spirit-survive-the-robotaxi-era/
- 要約：Rivianは[12月9日の発表会](https://rivian.com/stories/rivian-autonomy-and-ai-day-2026)で、Uber向けの無人配車車両D2を披露した。TechCrunchのTim De Chant氏が12日に考察したのは、不特定多数が交代で使う車に自家用車と同じ設計が合うかという点だ。似た車が何台も迎えに来る場所では、前後のライトバーの色を変え、後部の側面ガラスに乗客のイニシャルを表示することで、自分の車を見分けられるようにした。

  車内に長く物を置かない乗客には、グローブボックスや座席裏のポケットは忘れ物の死角にもなる。D2はこうした収納をなくし、置き忘れを車内カメラで検知してUberアプリで知らせる設計にした。運行は2028年にUber限定で始める計画だ。乗り間違いや忘れ物がどこまで減るかは運行実績を待ちたい。

<!-- radar-visual:rivian-d2-design-source -->
[![RivianのCEOがD2の後部側面ガラスに光るイニシャル「RJ」を指している](<https://techcrunch.com/wp-content/uploads/2026/12/rivian-d2-rider-initials.jpg?w=680>)](<https://techcrunch.com/wp-content/uploads/2026/12/rivian-d2-rider-initials.jpg?w=680>)

*何台も迎えに来たとき、ライトの色に加えて側面のイニシャルでも自分の車を確かめられる。乗車前に車を見分ける場面の実演だ。 画像出典：[Rivian / TechCrunch](https://techcrunch.com/2026/12/12/can-rivians-adventurous-spirit-survive-the-robotaxi-era/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:rivian-d2-design-source -->
