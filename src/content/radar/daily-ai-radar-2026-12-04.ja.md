---
title: "AIレーダー日報：2026-12-04"
date: 2026-12-04
category: radar
cadence: daily
radarFormat: 2
lang: ja
plainSummary: "米国の新法が、AIデータセンターの新たな系統接続で増える費用の負担を定めた。CognitionとBasetenはそれぞれ資金調達を発表し、Qwen4は重みを公開、MiniMaxはM4のAPIを提供開始。Databricksの検証では、再試行を認めると開発エージェントの順位が変わった。"
coverImage: /images/radar/daily-ai-radar-2026-12-04.ja-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-04.ja-ce2a006d12eacabe15660eb31137db9ecb06a52c28a65fd72b00508dd0cb0e30.mp3
audioDuration: 1418
audioSize: 11345755
audioNotice: 音声は本号の日本語本文をもとにNotebookLMが生成しました。
draft: false
tags: []
---

対象期間：2026-12-03 12:00から2026-12-04 12:00まで（日本時間、開始時刻を含まず、終了時刻を含む）。

## 今日の重要な変化

- [米国で新法が成立。新たに系統接続するAIデータセンターなどが原則として供給費用の増加分を負担する。州が承認済みの契約には経過措置がある。](#radar-data-centers-grid-costs)
- [Qwen4-35B-A3B の重みをダウンロードできるようになった。テキスト、画像、動画を入力できる。](#radar-qwen4-open-weights)
- [Devinの開発元Cognitionが30億ドル超を調達。同社によると、Devinが作成してマージされたプルリクエストは1日当たりで9月から95%増えた。](#radar-cognition-funding-devin)

## 産業とガバナンス

### 米国で新法成立、新たに系統接続するAIデータセンターの追加費用負担を明確化

<a id="radar-data-centers-grid-costs"></a>

- 出典：U.S. Congress / The White House
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-03
- リンク：https://www.govinfo.gov/content/pkg/BILLS-119hr2347enr/html/BILLS-119hr2347enr.htm
- 要約：米大統領が12月3日、エネルギー事業の許認可を改める法律に署名した。第2107条が設けた小売電力のルールは、AIの学習・展開・サービス提供などを主な用途とするデータセンターや、法定の定義を満たす他の計算施設を対象に含める。一般の商業・工業施設に付帯する計算機器は除く。成立日以降に新たに系統接続する対象施設に電気を供給するための小売段階の増分費用は、その施設から回収し、他の小売顧客の料金には転嫁できない。発電・送電・配電設備の新設や増強が必要なら、電力会社は事前に施設の所有者や運営者に合理的な資金保証または拠出を求める。成立前に州が承認した供給契約は引き続き有効で、州法が認める範囲で州が改定できる。連邦の送電料金をめぐる具体的な規則は連邦エネルギー規制委員会が今後定める。 [ホワイトハウスの署名発表](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/)

### 米上院がNVIDIAに質疑：輸出管理はチップの最終利用者まで追えるか

<a id="radar-nvidia-senate-export-oversight"></a>

- 出典：TechCrunch
- 情報経路：報道
- エビデンス区分：取材調査
- 初出日：2026-12-03
- リンク：https://techcrunch.com/2026/12/03/nvidia-ceo-jensen-huangs-credibility-takes-a-beating-in-the-senate/
- 要約：TechCrunchの現地報道によると、12月3日、米上院銀行委員会の与野党議員がNVIDIAのジェンスン・フアンCEOに質問しました。焦点の一つは、先端チップが第三国の仲介業者を通じて中国に流れたか、また遠隔で計算資源を提供する場合に実際の利用者をどう確認するかです。議員は、同社がいつ事情を把握し、販売先の先にいる顧客をどう審査したかを問いました。フアン氏はチップの密輸があることを認める一方、不正に転売・移送するおそれがあると同社が判断した顧客への販売は否定し、順守体制と追跡を強化する方針を示しました。販売代理店やクラウド事業者にとっては、取引上の購入者、機器の設置先、利用者が一致しない場合に何を確認すべきかという問題です。公聴会は議会による監督であり、違反が認定されたり、新しい輸出ルールが発効したりしたことを意味するものではありません。

### Devinを開発するCognition、評価額780億ドルで30億ドル超を調達

<a id="radar-cognition-funding-devin"></a>

- 出典：Cognition
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-03
- リンク：https://cognition.com/blog/cognition-at-78b
- 要約：Cognitionが新たな資金調達を発表した。同社によると、前回調達した9月から、Devinが作成し、マージされたプルリクエストの1日当たりの件数は95%増えた。直近の売上高を年換算した額は9億ドル弱から14億ドル超に伸びた。マージ件数だけでは個々の変更の規模や品質は分からない。年換算の数字も通期の売上実績ではない。

### Baseten、シリーズGで30億ドル調達。2回に分けて異なる評価額を適用

<a id="radar-baseten-series-g"></a>

- 出典：Baseten
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-03
- リンク：https://www.baseten.co/blog/announcing-our-series-g/
- 要約：企業向けにモデルの推論基盤を提供するBasetenは、Sands CapitalとAltimeter Capitalの主導で資金を調達した。[同社の発表](https://www.globenewswire.com/news-release/2026/12/03/3415029/0/en/Baseten-Raises-3-Billion-to-Help-Companies-Build-Durable-Intelligence.html)によると、30億ドルを2回に分けて調達した際の評価額は、それぞれ260億ドル、300億ドルだった。Basetenが顧客として挙げた企業の一つがCognitionだ。開発チームにDevinを販売する同社は、モデルの推論サービスを購入する側でもある。

### AikidoがシリーズCで3億7000万ドルを調達、検知から修正までをつなぐ

<a id="radar-aikido-series-c"></a>

- 出典：Aikido Security
- 情報経路：ブログ
- エビデンス区分：公表資料
- 初出日：2026-12-03
- リンク：https://www.aikido.dev/blog/funding-series-c
- 要約：ベルギーのセキュリティ企業Aikido Securityは、PSGが主導するシリーズCで3億7000万ドルを調達したと発表しました。公表した企業評価額は40億ドルです。同社の問題意識は、検知が速くなっても、警告をアプリ、クラウド基盤、端末の担当チーム間で回していれば、修正までの時間は短くならないというものです。新たな資金で企業向けクラウド、端末、従業員のセキュリティを拡充し、同じ基盤で修正まで扱える範囲を広げる方針です。導入側が比較すべきなのは、警告件数だけでなく、発見から修正完了までにかかる時間です。40億ドルは今回の調達時の評価額で、売上高ではありません。拡充は計画段階の内容を含みます。

### Docusign決算：契約管理の全社ARRに占める割合が15.1%から17.4%に

<a id="radar-docusign-q3-iam"></a>

- 出典：Docusign / SEC EDGAR
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-03
- リンク：https://www.sec.gov/Archives/edgar/data/1261333/000126133326000108/q327ex-991er.htm
- 要約：Docusignが発表した2027年度第3四半期（2026年10月31日まで）の売上高は8億9690万ドルで、前年同期比9.6%増でした。インテリジェント契約管理（IAM）が全社の年間経常収益（ARR）に占める割合は17.4%で、7月末の15.1%から上昇。第4四半期末の19〜20%は会社予想で、実績ではありません。ARRは有効な顧客契約を年換算した指標で、IAMにはAI以外の機能も含まれます。この割合が示すのは契約管理製品がサブスクリプション事業に占める比重で、AI機能単独の売上高ではありません。同社によると、Iris、既製のエージェント、またはAgent Studioで作ったエージェントを使う月間アクティブアカウント数は、10月に7月の10倍を超えましたが、元のアカウント数は公表されていません。

### OpenAI財団が1億ドルの拠出を表明、非営利団体が自らAI技術者を雇用

<a id="radar-frontier-for-all-fellows"></a>

- 出典：OpenAI Foundation
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-03
- リンク：https://openaifoundation.org/news/introducing-frontier-for-all
- 要約：OpenAI財団は、非営利団体の技術チーム増強や個別のプロジェクトへの専門家派遣を支援する「Frontier for All」を始め、総額1億ドルの拠出を表明した。支援策の一つが、技術者を有給で2年間雇う制度だ。財団は第1期の受け入れ先として30団体に声をかけた。候補者の一次選考と技術面接は財団が担うが、採否を決めて雇用し、仕事を割り振るのは各団体だ。使うAIツールも団体が選べる。

## プロダクトと実際の導入

### Qwen4-35B-A3Bの重みを公開、自社の設備で動かす選択肢に

<a id="radar-qwen4-open-weights"></a>

- 出典：Qwen
- 情報経路：公式
- エビデンス区分：プロジェクト説明
- 初出日：2026-12-04
- リンク：https://huggingface.co/Qwen/Qwen4-35B-A3B
- 要約：Qwenチームが「Qwen4-35B-A3B」の重みを公開した。テキスト、画像、動画を受け取り、テキストを出力する。標準で100万トークンのコンテキストに対応する。重みはすでにダウンロードでき、ライセンスはApache 2.0。組織内のデータを自社設備で処理したいチームには、実際に配備できるモデルが加わった。必要なメモリーは重み全体と推論設定によって変わる。 [チームの発表](https://x.com/Alibaba_Qwen/status/2128672205282435077) · [重みのライセンス](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/LICENSE)

Mac向けの実行環境でも、[oMLX 0.8.5](https://github.com/jundot/omlx/releases/tag/v0.8.5)がQwen4-35B-A3Bなどの混合エキスパートモデルに対応した。

### MiniMax M4はAPIで利用可能に、モデルの重みは未公開

<a id="radar-minimax-m4"></a>

- 出典：MiniMax
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-03
- リンク：https://platform.minimax.io/docs/release-notes/models
- 要約：MiniMaxは12月3日、マルチモーダルモデルM4のAPIを公開した。M PlanとMiniMax Codeからも利用でき、コンテキストの上限は100万トークン。開発者はホストされたサービスにアプリを接続できる。自社環境で動かすための重みについて、同社は社内と第三者による安全性評価を終えた後に公開する予定としている。 [提供開始時の公式発表](https://x.com/MiniMax_AI/status/2128508504067436763)

### 3M、営業で利用中のAWS Quickを従業員3万人に広げる計画

<a id="radar-3m-aws-quick"></a>

- 出典：3M / Amazon Web Services
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-03
- リンク：https://press.aboutamazon.com/aws/2026/12/3m-expands-its-collaboration-with-aws-to-scale-enterprise-ai
- 要約：3MとAWSは協業の拡大を発表し、業務アシスタントAWS Quickを従業員3万人に展開する目標を示した。3Mの営業担当者はすでに顧客情報の整理や商談の準備、作業手順の作成に利用している。3万人は今後の社内展開の対象で、完了時期や現在の利用者数は公表されていない。産業分野の顧客向けの質問応答ツール「Ask 3M」は6月に提供を始めた別のサービスだ。 [AWSによる既存利用の紹介](https://aws.amazon.com/solutions/case-studies/3m-aws-quick/)

### GoogleがMedGemma 2を公開、閲覧権限のある診療記録を院内で参照するアプリに

<a id="radar-google-medgemma-two"></a>

- 出典：Google
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-03
- リンク：https://blog.google/innovation-and-ai/technology/health/medgemma-2/
- 要約：Googleは医療ソフトウェアの開発者向けにMedGemma 2を公開した。医療従事者が足りない情報に気づき、権限の範囲内で診療記録を参照し、院内指針を引用した回答を得るためのツールを開発できる。26B版はサーバーなどでの利用を想定し、E4B版ならスマートフォンやタブレットでアプリをオフラインでも動かせる。Googleは、利用現場での検証と医療従事者による監督を前提としている。

### MetaのMuse Charm、米国の実店舗でも数量限定で販売開始

<a id="radar-meta-muse-charm-stores"></a>

- 出典：Meta
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-03
- リンク：https://about.fb.com/news/2026/12/meet-muse-charm-the-on-the-go-device-made-just-for-your-muse/
- 要約：Metaは12月3日から、米国の18歳以上を対象としたMuse Charmを、在庫がある限りMeta Labの店舗でも販売すると発表しました。新しいのは店頭で買えるようになったことで、既存のAIアシスタントMuseの初公開ではありません。指紋センサー付きのボタンを押し、音声で伝えたり、必要なときに写真を撮ったりして、同じMuseに用事を頼めます。Verizonの5GまたはWi‑Fiでつながるため、スマートフォンを取り出したり、AIグラスを着けたりする必要はありません。アプリやグラスに加えて専用端末から使えるようになったのが変化です。販売開始の発表であり、各店舗の在庫が保証されるわけではありません。

<!-- radar-visual:muse-charm-carried-with-keys -->
[![鍵と一緒に下げた黒いMuse Charm。本体の画面にはMuseのキャラクターが表示されている](<https://about.fb.com/wp-content/uploads/2026/12/01_Muse-Charm-goes-everywhere-you-go_Carousel-02.jpg?w=1200>)](<https://about.fb.com/wp-content/uploads/2026/12/01_Muse-Charm-goes-everywhere-you-go_Carousel-02.jpg?w=1200>)

*鍵と並んでいるので、アクセサリーのように持ち歩ける大きさがわかります。本体の画面にはMuseのキャラクターが表示されており、同じアシスタントに専用端末から話しかけられます。 画像出典：[Meta Newsroom](https://about.fb.com/news/2026/12/meet-muse-charm-the-on-the-go-device-made-just-for-your-muse/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:muse-charm-carried-with-keys -->

### AutomatticがMilesを買収：AIで作ったサイトをWordPressで編集し続けられる

<a id="radar-automattic-miles"></a>

- 出典：Automattic / Matt Mullenweg
- 情報経路：ブログ
- エビデンス区分：公表資料
- 初出日：2026-12-02
- リンク：https://ma.tt/2026/12/miles/
- 要約：AutomatticのMatt Mullenweg CEOが、米西海岸時間12月2日夜（日本時間3日午後）、WordPress向けのAIデザインエージェントMilesの買収を明らかにした。創業者のAndy Peatling氏も復帰する。Milesがブロックテーマで作ったサイトは、所有者がその後もWordPressの管理画面で内容やレイアウトを編集できる。Milesは運営を続け、開発チームはWordPress.comなどにも経験を生かす方針。買収額や他製品への提供時期は公表していない。

### Flyme、中国でのOTA更新で業務向けエージェント3種を統合へ

<a id="radar-ecarx-flyme-ota"></a>

- 出典：ECARX
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-03
- リンク：https://www.prnewswire.com/news-releases/flyme-aios-integrates-three-leading-ai-agents-into-flyme-ai-assistant-in-major-over-the-air-update-302956986.html
- 要約：ECARXは米東部時間12月3日22時（日本時間4日正午）、12月上旬から中国でFlyme AIOSのシステム更新を順次配信し、Flyme AIアシスタントの業務モードにTencent CloudのWorkBuddy、AlibabaのQwenWork、BaiduのDuMateを組み込む計画を発表しました。日常の軽い依頼は標準のアシスタントが処理し、資料整理や表計算の分析といった複数の手順を要する仕事では、同じ画面から外部のエージェントを選びます。元資料と欲しい成果物を指定し、後から編集できるレポートを作るといった使い方です。WorkBuddyでパソコンを遠隔操作するには端末の接続と利用者の許可が必要です。今回発表されたのは利用窓口を統合する計画で、対象機種の一覧や全端末への配信完了は示されていません。

## 能力とエビデンス

### Ai2がMolmo 3の重みを2サイズで公開、視点が変わっても画像内の同じ点を探す

<a id="radar-ai2-molmo3"></a>

- 出典：Ai2 / AllenAI
- 情報経路：ブログ
- エビデンス区分：著者の研究
- 初出日：2026-12-03
- リンク：https://allenai.org/blog/molmo3
- 要約：Ai2は視覚言語モデルMolmo 3の4B版と8B版を公開した。同じ部屋を別の方向から撮った2枚の写真で、物体上の対応する点を探したり、ある点の奥行きを推定したりできるという。「椅子がある」と画像を説明するだけでなく、角度が変わっても椅子の同じ箇所を指せるかを問う。両サイズの重みは入手でき、プロジェクトページでは学習コードとデータは今後公開するとしている。 [モデルと公開状況](https://allenai.org/molmo)

### 最大5回までやり直せると、コーディングエージェントの順位が逆転

<a id="radar-databricks-try-again"></a>

- 出典：Databricks
- 情報経路：ブログ
- エビデンス区分：著者の実測
- 初出日：2026-12-03
- リンク：https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard
- 要約：DatabricksはSWE-bench-Liveから97問を選んだ。不合格の場合、どの検査で失敗したかは伝えず、全体のうち何件に合格したかだけを示し、同じ作業環境で修正を続けさせた。初回の正答率ではSonnet 5がGPT-6 Solを10ポイント近く上回ったが、5回以内に解けた問題の割合ではGPT-6 Solが約5ポイント上回った。

この結果は課題やツール、やり直しの回数によって変わる。自動で1回しか実行しないなら初回の成功率が重要だ。再試行できるなら累積の解決率と併せて所要時間や費用も比べたい。

### OpenAIが示したアラインメントの測り方：固定テスト、実運用の観察、管理された監査

<a id="radar-openai-alignment-measurement"></a>

- 出典：OpenAI
- 情報経路：公式
- エビデンス区分：著者の研究
- 初出日：2026-12-03
- リンク：https://openai.com/index/how-we-measure-alignment/
- 要約：OpenAIは、エージェントが意図どおりに振る舞うかをどう測るかを説明しました。固定した課題はモデル間の比較や既知の問題の再確認に向きますが、モデルがテスト中だと見抜くことがあります。学習中や社内での実運用の観察は実際の仕事に近い反面、作業内容の変化や監視の死角に影響されます。管理された環境での敵対的監査は通常は見えにくい重大な失敗を見つけられますが、その事例から本番での発生率は推定できません。実際の対話を非識別化し、同じ出発点から複数モデルの続きの挙動をシミュレーションする方法も使いますが、ツールの応答に模擬環境だと気づかせる手がかりが残ることがあります。三つの方法は別の問いに答えるもので、確認できた新たな失敗は回帰テストに加えられても、一つの総合点でアラインメントの解決を証明することはできません。

## 構築と運用

### Cloudflare、耐量子暗号への全面移行目標を2029年から2027年に前倒し

<a id="radar-cloudflare-quantum-leap"></a>

- 出典：Cloudflare
- 情報経路：ブログ
- エビデンス区分：公表資料
- 初出日：2026-12-03
- リンク：https://blog.cloudflare.com/project-quantum-leap/
- 要約：Cloudflareは、AIで暗号研究が加速したことを理由に移行を2年前倒しする。[米政府による移行加速の呼びかけ](../daily-ai-radar-2026-12-03/#radar-us-agencies-cryptography)に続き、今回は同社の具体的な工程表が出た。社内の認証局など主要な構成要素を2026年末までに耐量子暗号に対応させ、2027年6月末までに社内向けと顧客向けの全インターフェースでトークンや暗号通信に対応する。同年末までに全製品と内部基盤へ広げる目標で、顧客が運用するサーバーの移行完了を意味しない。

### Gemini API：長い会話の途中でルールを変えても、キャッシュ済みの冒頭は書き換えない

<a id="radar-gemini-mid-conversation"></a>

- 出典：Google
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-03
- リンク：https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/
- 要約：Googleは、Gemini APIのInteractions API v1betaで、Gemini 4の全モデルを対象に公開プレビューを開始しました。開発者は最上位のシステム指示とツール定義を変えず、現在のユーザーメッセージの直前に`system_input`を追加して、会話の途中でルールや関数ツールを変更できます。この指示は最上位のシステム指示と同格で、矛盾する場合は新しい指示が優先されます。たとえば長い作業を読み取り専用に切り替える際に、書き込み用の関数を外しても、それ以前の入力は書き換わりません。条件を満たす入力には引き続きキャッシュ料金が適用され得ますが、キャッシュのヒットは保証されません。12月3日の発表時点では、MCPサーバーのツールは同じ方法では更新できず、Gemini Enterprise Agent Platformも未対応でした。モデルに見せるツールを変えても、実行時の権限確認は依然として必要です。

<!-- radar-visual:gemini-mid-turn-system-input -->
[![Googleの例では初期指示と最初の12ターンをキャッシュ済みのまま保ち、13ターン目のsystem_inputでリリース用ツールを外し、ログ用ツールを加える](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/inline_option_2_infra_2352x1458.width-1200.format-webp.webp>)](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/inline_option_2_infra_2352x1458.width-1200.format-webp.webp>)

*上段の初期指示と最初の12ターンはそのままです。13ターン目のsystem_inputでcreate_releaseを外してget_logsを追加すると、アシスタントはログを確認できると答えます。会話の冒頭を保ったままツールを入れ替えられる例です。 画像出典：[Google / The Keyword](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:gemini-mid-turn-system-input -->

### LangSmith Engine Goals：生成は成功したのに、なぜ成果物が使われないのか

<a id="radar-langsmith-engine-goals"></a>

- 出典：LangChain / Ben Tannyhill
- 情報経路：ブログ
- エビデンス区分：著者の説明
- 初出日：2026-12-03
- リンク：https://www.langchain.com/blog/goal-oriented-agent-improvement-langsmith-engine
- 要約：LangChainは、Engine Goalsで「生成したコンテンツが実際に公開される」といった業務目標を計測指標にし、エージェントの実行記録と結び付ける方法を紹介しています。似た依頼でも結果が違う記録を比べると、社内のContent Studioでは、ユーザーが最後のスライドだけの変更を頼んでも動画全体を生成し直し、承認済みの場面や尺、素材まで変えていました。編集処理は成功しても、途中で制作を諦めるユーザーがいたのです。そこで既存のプロジェクトを残して該当場面だけを修正し、同様の依頼を回帰テストに追加。指定した編集が反映され、無関係な部分が変わらないかを確認しました。開発元の社内事例であり、公開率がどれだけ改善したかは示されておらず、独立した比較実験でもありません。

<!-- radar-visual:langsmith-content-studio-revision -->
[![LangSmith Engineの事例画面。エンディングの修正で承認済みのシーンも再生成され、下部にその実行履歴が示されている](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b11ac94b89702bf3acd2ecf_Content%20Studio%20Goals%202.png>)](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b11ac94b89702bf3acd2ecf_Content%20Studio%20Goals%202.png>)

*下部の実行履歴では、エンディングだけの修正依頼で承認済みのシーンや映像、タイミングまで変わっています。画面はこの実行をコンテンツが公開されたかどうかと結び付けており、チームは修正範囲を該当シーンに絞りました。 画像出典：[LangChain / LangSmith Engine](https://www.langchain.com/blog/goal-oriented-agent-improvement-langsmith-engine)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:langsmith-content-studio-revision -->
