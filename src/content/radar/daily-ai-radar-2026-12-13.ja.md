---
title: "AIレーダー日報：2026-12-13"
date: 2026-12-13
category: radar
cadence: daily
radarFormat: 2
lang: ja
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-13.ja.mp3
audioDuration: 1170
audioSize: 9357105
audioNotice: 本号の音声は、確定した日本語原稿をもとにNotebookLMで生成しました。
coverImage: /images/radar/daily-ai-radar-2026-12-13.ja-infographic.webp
plainSummary: "AIの安全性に携わった2人が、モデルを次の研究開発に投入する時期を法律で制限するよう訴えた。Raschka氏は大規模言語モデルの設計の系譜を整理。DatasetteにBlueskyでログインできるようになった。"
tags: []
---

補刊の対象期間：2026-12-12 12:00〜2026-12-13 12:00（日本時間。開始時刻は含まず、終了時刻は含む）。

## 今日の重要な変化

- [AnthropicとOpenAIで安全性を担当していた2人が、法制化を働きかける理由を語った。論点の一つは、重みを変えたモデルをいつから次世代のモデル開発に使ってよいかだ。](#radar-encode-research-pacing)
- [二つのモデルの設計が似ていれば、一方が他方を参考にしたと言えるのか。Raschka氏は、引用が確認できる場合と、共通点だけが見つかった場合を2種類の線で描き分けた。](#radar-raschka-architecture-lineage)

## 産業とガバナンス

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
