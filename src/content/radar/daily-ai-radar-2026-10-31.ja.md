---
title: "AIレーダー日報：2026-10-31"
date: 2026-10-31
category: radar
cadence: daily
radarFormat: 2
lang: ja
tags: []
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-10-31.ja.mp3
audioDuration: 1177
audioSize: 9413883
coverImage: /images/radar/daily-ai-radar-2026-10-31.ja-infographic.webp
audioNotice: "表紙とAI音声は初版（7件）のものです。本文は4件を追加し、全11件に更新しました。"
draft: false
plainSummary: "トヨタとWaymoは国内での初期運行計画を示し、Ollieは終了日を公表。xAIの電源訴訟とCognizantの顧客支援体制を追う。"
---

対象期間：2026-10-30 12:00 から 2026-10-31 12:00（日本時間、開始時刻を含まず終了時刻を含む）。初出日が分からないプロジェクトには確認日を別記した。

## 今日の重要な変化

- [トヨタが高岡工場でWaymoの機器を搭載、2027年に国内で初期運行へ](#radar-waymo-toyota-japan)
- [家庭向けOllieがサービス終了へ、ほかに残っていない予定はあるか](#radar-ollie-end-date)
- [xAIの訴え却下の申し立てを地裁が退ける、仮差し止めは未決](#radar-colossus-permit-ruling)

## プロダクトと実際の導入

### トヨタとWaymo、国内での初期運行に向けて高岡工場でbZ4Xに機器を搭載

<a id="radar-waymo-toyota-japan"></a>

- 出典：Toyota / Waymo
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-10-30
- リンク：https://global.toyota/jp/newsroom/corporate/44960910.html
- 要約：トヨタとWaymoは2025年4月の基本合意を具体化し、車種、生産拠点、最初に運行する市場を示した。愛知県豊田市の高岡工場で、bZ4Xの車両組み立てからWaymoの自動運転用ハードウェアの搭載までを行う。2027年に日本で試験・検証を含む初期運行を始め、その後数年かけて英国などにもこの車両を導入する計画だ。利用者が配車を頼めるようになる時期については、一般向けの有料サービスの開始日や対象地域、料金までは示していない。

### 家庭向けアシスタントOllie、11月6日にサービス終了へ

<a id="radar-ollie-end-date"></a>

- 出典：Bill Lennon / Ollie
- 情報経路：X
- エビデンス区分：著者の説明
- 初出日：2026-10-30
- リンク：https://x.com/blennon_/status/2116224673709257048
- 要約：Ollieのビル・レノンCEOは、家庭向けのパーソナルアシスタントを11月6日に終了する予定だと公表した。MuseやInstinctなどの参入で、独自性を打ち出しながら利用を広げ、必要な資金を調達するのが難しくなったという。これは経営側による説明で、利用者の離脱率や実際の乗り換え先は示していない。日々の予定をこのサービスに任せている家庭は、Ollieだけに残る通知と、別のカレンダーにも登録済みの予定を分けて確認しておきたい。

### MonsterHouse：1台のワークステーションと2基のGPUで動く音声キャラクター試作

<a id="radar-monsterhouse"></a>

- 出典：NVIDIA／Rick Grandy、Maryam Motamedi
- 情報経路：ブログ
- エビデンス区分：著者の説明
- 初出日：2026-10-30
- リンク：https://huggingface.co/blog/nvidia/nemotron-halloween
- 要約：著者はNemotron ASR、4bit量子化したBolt E4BとLoRA、Magpie TTS、Audio2Face-3Dをつなぎ、訪問者と会話するガレージドアを作った。遭遇状態はアプリが保持し、用意した台詞と録音キャッシュで対話生成と音声合成を別々に省略する。加工前の音声で口を動かし、効果を加えた別系統を観客へ流す。1台の中で言語・音声処理とUnreal描画を2基のGPUに分担させており、単一GPU構成ではない。NVIDIA社員の著者が報告する発話終了から出音までの中央値は新規生成1.70秒、キャッシュ0.72秒で、300ミリ秒の無音検出待ちを含む。独立評価ではない。羊の衣装認識は合成映像の再生実験で、夜間の実際の訪問者は未検証。MonsterHouse全体のコードも配布用にはまとめられていない。

<!-- radar-visual:monsterhouse -->
[![MonsterHouseの新規対話、用意した台詞、音声合成と録音キャッシュの分岐](<https://cdn-uploads.huggingface.co/production/uploads/6ab2a746c7d0655b3d8dfbb9/iVLQ71tHCdvLRIuaJ6oLk.png>)](<https://cdn-uploads.huggingface.co/production/uploads/6ab2a746c7d0655b3d8dfbb9/iVLQ71tHCdvLRIuaJ6oLk.png>)

*遭遇コントローラーで新規対話と用意した台詞に分かれ、音声検索では合成と録音キャッシュを使い分ける。下部では口を動かす加工前音声と観客向けの効果音を分離。左の人数追跡と衣装説明は音声経路とは別系統だ。 画像出典：[NVIDIA／Rick Grandy、Maryam Motamedi](https://huggingface.co/blog/nvidia/nemotron-halloween)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:monsterhouse -->

### Everyのエンジニアの考察：コード工場が速くなった後、学習と関与をどこに残すか

<a id="radar-coding-agency"></a>

- 出典：Every／Loren Stewart
- 情報経路：Newsletter
- エビデンス区分：見解・推論
- 初出日：2026-10-30
- リンク：https://every.to/source-code/what-karl-marx-would-say-about-my-coding-agents
- 要約：Loren Stewartは計画後の並列実装、自動テスト、独立レビューを代理に任せるコード工場を紹介する。納品は速いと感じる一方、42ファイル・約3000行の変更を前に、コードを所有していても小さな実装判断を理解していないと気づいた。マルクスの疎外を手掛かりに、成果、作る行為、自分の技能、同僚との関係からの距離を考える。提案は三つのモードを選び分けることだ。反復作業は自律化し、理解したい複雑なシステムは重要判断の前に確認点を置き、練習や楽しさを残したい部分は自分で書く。Everyのエンジニアによる個人の経験と価値判断であり、代理が全ての技術者の技能を低下させると示した研究でも、独立した生産性測定でもない。

## 産業とガバナンス

### xAIのデータセンター電源訴訟は継続、仮差し止めは未決

<a id="radar-colossus-permit-ruling"></a>

- 出典：Earthjustice / NAACP
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-10-30
- リンク：https://earthjustice.org/press/2026/court-denies-xais-motion-to-dismiss-air-pollution-lawsuit-against-elon-musks-company
- 要約：全米黒人地位向上協会（NAACP）を代理するEarthjusticeによると、米ミシシッピ州北部地区連邦地裁はxAIによる訴えの却下申し立てを退けた。争点は、データセンター「Colossus 2」に電力を供給するガスタービンに大気汚染物質の排出許可が必要かどうかだ。原告側弁護団の説明では、裁判所は発電設備を移動発生源とみなし許可を免除するという主張を認めなかった。暫定的な電源でも許認可を工程に織り込む必要がある。仮差し止めの判断はまだ出ておらず、施設の停止命令が出たわけではない。

### CognizantがOpenAI案件に2万5千人超の体制、まず3分野に注力

<a id="radar-cognizant-openai-delivery"></a>

- 出典：Cognizant
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-10-30
- リンク：https://www.prnewswire.com/news-releases/cognizant-commits-more-than-25-000-professionals-to-openai-delivery-as-enterprises-move-frontier-ai-into-production-302924550.html
- 要約：Cognizantは2万5千人を超える専門職をまとめるOpenAI Frontier Capability Groupを設けた。まずはCodexによるソフトウェア開発、既存アプリの刷新、エージェントを使った顧客対応を支援する。同社によると、自社の営業・カスタマーサクセス部門はすでにOpenAIのモデルを使って商談の機会を探している。発表には、2万1千人超の社員が研修を修了し延べ4万個超のバッジを取得したともある。人員規模と研修実績は別の指標だ。顧客への定着度を知るには、実際に本番で使い続けている業務の数が要る。

### 共通のAI学習選好シグナル：OpenAIが支持を表明、実装は今後数か月

<a id="radar-shared-training-preference"></a>

- 出典：OpenAI
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-10-30
- リンク：https://openai.com/index/helping-websites-express-ai-training-preferences
- 要約：OpenAIはrobots.txtの共通シグナルを尊重し、基盤となる生成AIの学習に関する希望を複数の参加事業者へ伝えられるようにすると発表した。事業者ごとにクローラー規則を管理する負担を減らす狙いがある。IETF AI Preferences作業部会の議論を踏まえた任意の協調で、標準が確定し全面適用されたという意味ではない。実装は今後数か月を予定し、詳細はその時点で公表する。既存のrobots.txtによるクローラー制御は置き換えず、引き続き有効だ。支持の約束とサーバー側の実装済み状態は区別する必要があり、学習選好の表示を全用途のアクセス制御と同一視するべきでもない。

### 未成年保護とコミュニティ安全報告：OpenAIが厳しい境界と今後の開示を予告

<a id="radar-community-safety"></a>

- 出典：OpenAI
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-10-30
- リンク：https://openai.com/index/community-safety-report-and-new-protections-for-teens
- 要約：OpenAIは未成年者の保護を強化し、新たな対策を今後数週間で段階的に導入する予定だ。初回のコミュニティ安全報告は2026年下半期を対象に2027年初めに公表し、その後は半年ごとに更新する計画だ。第3四半期に法執行機関へ200件超を付託したという同社の数字は活動件数であり、実際に阻止した事件の数や対策全体の効果を示すものではない。

## 能力とエビデンス

### NESformer：6502回路をモデルへコンパイル、学習でゲーム能力を得たわけではない

<a id="radar-nesformer"></a>

- 出典：Simon Willison／Drew Breunig
- 情報経路：ブログ、GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-10-30
- リンク：https://simonwillison.net/2026/Oct/30/nesformer/
- 要約：Drew Breunigの[プロジェクト説明](https://github.com/dbreunig/nesformer)では、6502 CPUの回路をQwen3.5構造と互換性のある重みへコンパイルし、Gated DeltaNetの状態にレジスター、2KBの作業用RAM、32KBのプログラムROMを保持する。学習は行わず、トークン単位の実行も、言語モデルがデータからエミュレーターを習得した結果ではない。PPU描画、コントローラー、一部のタイミング処理はホスト側に残る。フレーム一致は開発者自身のテスト結果で、NES全体が重みに入ったわけではない。NROMと公式命令のみを扱い、音声はなく、実機より150〜290倍遅い。実用的なゲーム性能より、回路・状態・モデル構造の対応を検査できる点に意味がある。

<!-- radar-visual:nesformer -->
[![NESformerによるFull Gameのプロジェクト公式GIFデモ](<https://github.com/dbreunig/nesformer/raw/main/examples/full_game.gif>)](<https://github.com/dbreunig/nesformer/raw/main/examples/full_game.gif>)

*プロジェクトが公開したFull GameのデモGIF。描画はホスト側のPPUが担い、重みはCPU状態を進める。この動画だけでリアルタイム動作やNES全体のモデル内実装は証明できない。 画像出典：[Drew Breunig／Full Game（Doug Fraker）](https://simonwillison.net/2026/Oct/30/nesformer/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:nesformer -->

## 構築と運用

### Vectorless RAG：目次で長文書をたどる代わりに、モデル呼び出しが増える

<a id="radar-vectorless-rag"></a>

- 出典：Daily Dose of Data Science
- 情報経路：Newsletter
- エビデンス区分：見解・推論
- 初出日：2026-10-30
- リンク：https://blog.dailydoseofds.com/p/rag-vs-vectorless-rag-clearly-explained
- 要約：記事は類似度検索の二つの弱点を説明する。年度だけが異なる段落は混同されやすく、付録への参照文は拾えても、答えの表が検索されないことがある。目次ツリー方式は見出し・ページ範囲・要約を索引化し、モデルが節全体を開き、証拠不足なら別の節を調べる。年次報告書や契約、マニュアル向けで、無関係な短文の集合に一律で適用するものではない。紹介されたPageIndexチームのNVIDIA年次報告書5年分・63問の自社テストでは、ツリー方式が全問正解、千回約110ドル。ベクトルtop-100は92.1%で約134ドル、top-10は約15ドルだが最高76.2%だった。特定の文書・設定に限る第一者評価であり、一般的な優劣は示さない。複数回のモデル呼び出し、索引作成費用、未公開の遅延も判断材料になる。

<!-- radar-visual:rag-tree -->
[![年次報告書の見出し、ページ範囲、要約を目次ツリーに整理する図](<https://substack-post-media.s3.amazonaws.com/public/images/e1d96027-735d-413d-87cc-e7ab7ad71d88_2752x1536.jpeg>)](<https://substack-post-media.s3.amazonaws.com/public/images/e1d96027-735d-413d-87cc-e7ab7ad71d88_2752x1536.jpeg>)

*左の年次報告書から節、下位節、付録Gへ矢印をたどる。右のノードには見出し、ページ範囲、要約が入る。モデルが文書内を探す索引の図であり、正答率・費用・遅延の測定結果ではない。 画像出典：[Daily Dose of Data Science](https://blog.dailydoseofds.com/p/rag-vs-vectorless-rag-clearly-explained)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:rag-tree -->

### OpenBotの現状：コンピューター、操作権限、監査を同じ基盤にまとめる

<a id="radar-openbot-observation"></a>

- 出典：CopilotKit
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：未確認
- 確認日：2026-10-31
- リンク：https://github.com/CopilotKit/OpenBot
- 要約：GitHub Trendingで確認したこのプロジェクトは、AG-UIを介して異なるフレームワークのエージェントを接続する。「同僚」ごとにブラウザーのログイン状態、ファイル、許可されたツールを持たせ、実行前の方針判定と実行後の監査を集約する。利用者は画面を見て操作を引き継ぎ、再び代理へ戻せる。READMEは活発に開発中のbetaテンプレートと明記し、完成したホスト型製品ではない。Docker、Bun、CopilotKit Intelligenceのプロジェクト／ライセンスとモデルの認証情報が必要だ。ローカル例の単一ユーザーモードは要求を同じ管理者として扱うため、他者へ公開する前にログイン設定が必要になる。自前運用や監査画面だけで安全な隔離が証明されるわけではない。現状の実装説明であり、独立した安全性検証や本日初公開という主張ではない。
