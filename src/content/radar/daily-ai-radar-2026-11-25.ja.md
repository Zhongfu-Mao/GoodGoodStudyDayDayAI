---
title: "AIレーダー日報：2026-11-25"
date: 2026-11-25
category: radar
cadence: daily
radarFormat: 2
lang: ja
draft: false
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-25.ja-infographic.webp
---

対象期間：2026-11-24 12:00から2026-11-25 12:00まで（日本時間、開始を含まず終了を含む）。

## 今日の重要な変化

- [Character.AIの破産手続きで問われる、売却後のプライバシー保護](#radar-character-chat-sale-objection)
- [Google Workspaceの接続要件、移行が必要なエージェントは？](#radar-workspace-agent-access)
- [Museに買い物を任せる際も上限額はウォルマート側で指定](#radar-walmart-muse-cart)

## 産業とガバナンス

### Character.AIの資産売却、米各州の司法長官が非公開の会話の譲渡に異議

<a id="radar-character-chat-sale-objection"></a>

- 出典：California Department of Justice
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-24
- リンク：https://oag.ca.gov/news/press-releases/attorney-general-bonta-opposes-asset-sale-characterai-amid-child-safety-concerns
- 要約：カリフォルニア州司法長官は11月24日、複数州がCharacter.AIの資産売却案を退けるよう破産裁判所に求めたと公表した。当時12月1日に予定されていた競売の対象には、米国の2,100万超のアカウントの会話履歴が含まれ、うち210万超は未成年者が登録したものだという。履歴には利用者情報やIPアドレスも結び付く一方、買い手が従来のプライバシー上の約束を守り、削除要請に応じる義務がないと指摘した。数字は実人数ではなくアカウント数で、異議申し立ては売却禁止の決定でもない。

### Google Workspaceがエージェント向けの二つの窓口を一般提供。外部ツールは移行準備へ

<a id="radar-workspace-agent-access"></a>

- 出典：Google Workspace
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-25
- リンク：https://workspace.google.com/blog/product-announcements/built-for-trust-and-control-new-ai-agent-protections-and-developer-tools-in-google-workspace
- 要約：GoogleはWorkspaceのMCPサーバーとコマンドラインツールの一般提供を発表した。前者はクラウドやウェブのエージェント向けで、後者はデスクトップでの作業にも使える。外部のAIエージェントには専用のOAuthクライアントIDを求める。管理者は通常のアプリと代理操作を区別し、メールの送信や共有設定の変更を組織の方針に沿って管理できる。新しい接続要件の技術的な適用は2027年2月1日から。[開発者向けの説明](https://developers.google.com/workspace/release-notes)によると、社内用のエージェントは引き続きREST APIを選べる。従来のAPIを一律に廃止する措置ではない。

### LangSmithのISO/IEC 42001説明：権限、テスト、改善の証拠を残す

<a id="radar-iso-governance"></a>

- 出典：LangChain / LangSmith
- 情報経路：公式、ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-24
- リンク：https://www.langchain.com/blog/ai-governance-iso-iec-42001-langsmith
- 要約：LangChainはAIマネジメントシステムがISO/IEC 42001認証を取得し、対象はLangSmithの一般提供機能と自社管理モデルの推論を含むと説明しています。誰が行動を許可されるか、公開前にどう試すか、運用中に何が起きたか、その後どう改善するかという四つの問いに実例を対応させています。権限分担や人の承認を要するツール呼び出しを記録し、データセット、コード、採点規則の版を固定。「空の回答は失敗する」といった評価器自体の挙動もテストします。運用フィードバックを回帰テストや修正PRへ戻し、最終マージは人がレビューします。これは管理の証拠をつなぐ方法であり、各回答の正しさの認証でも、顧客導入の自動的な適合でもありません。認証状態と範囲は同社の第一者説明で、具体的な証明書や適用条件は別途確認が必要です。

## プロダクトと実際の導入

### ウォルマートがMetaのMuseに買い物機能を開放。上限額は小売側のアカウントで設定

<a id="radar-walmart-muse-cart"></a>

- 出典：Walmart
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-24
- リンク：https://corporate.walmart.com/news/2026/11/black-friday-deals-with-meta-muse
- 要約：11月24日から、Museにウォルマートのブラックフライデー特価品を探してもらい、会話の中で決済まで進められる。買い物リストを受け取ったMuseは、ウォルマートの窓口に希望を伝え、商品の照合はウォルマートが行う。利用者はカートに初めて商品を入れる際に同社のアカウントで代理用プロフィールを作り、利用上限額を設定する。購入を承認したり、代理注文の履歴を確認したりすることも可能だ。決済には登録済みのカードを使い、返品には同社の規定が適用される。窓口は変わっても、権限管理と購入後の対応は小売側に残る。

### ゴールデンステート、会場での観客参加と社内アシスタントにGeminiを活用

<a id="radar-golden-state-gemini"></a>

- 出典：Google
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-24
- リンク：https://blog.google/products-and-platforms/products/gemini/gemini-golden-state/
- 要約：Googleは11月24日、ウォリアーズとWNBAのヴァルキリーズ、両チームの本拠地チェイス・センターを対象に提携を拡大すると発表した。観客向けには会場の大型ビジョンや場外のデジタル媒体を通じた参加型の企画を予定する。運営側では法人向けGeminiの導入が進み、事業部門とバスケットボール運営部門で専用のアシスタントを作る。観客が何を楽しめるかと、職員の仕事がどう変わるかでは評価の仕方が異なる。社内でどの判断に関わるのか、作業時間がどれだけ減ったかは明らかにしていない。

### EveryがChecksを見直す：成果物を先に見て、具体的な反応をチェックへ変える

<a id="radar-every-checks"></a>

- 出典：Every / Context Window
- 情報経路：Newsletter、ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-24
- リンク：https://every.to/context-window/google-s-neon-is-great-on-a-short-leash
- 要約：Everyはこの号で評価ツールChecksの再設計を紹介しました。同僚八人への聞き取りを受け、点数から始めるのではなく、まず実際の出力を眺めてもらい、「この文は違う」「ここは良い」といった反応を記録し、明確な二値チェックへ変える方向です。タスク別のモデルの違いを見せることやクラウド実行も求められており、まだ社内で改善中の仕事を全面公開済みの製品と扱うべきではありません。同じ号のNeon体験談も、美しい図や動画分析ができても、引用記事の正しさやその後の実行、監督不要の信頼性までは保証しないと示唆します。観察できる成果と反応を先に残して点数を解釈するというチームの経験・設計方針であり、誤判定をなくした実験ではありません。

## 能力とエビデンス

### GPT-6のタンパク質設計研究：結合の実験結果はあるが、全工程には専用モデルが必要

<a id="radar-protein-design"></a>

- 出典：OpenAI / Onava
- 情報経路：公式、ブログ
- エビデンス区分：著者の研究
- 初出日：2026-11-24
- リンク：https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities
- 要約：OpenAIは、汎用モデルが推論とコードでタンパク質の骨格を提案し、配列を再設計し、分子の結合を予測する研究を紹介しました。Onavaとの最初の実験では、GPT-6.2の骨格に基づく小型結合タンパク質322個を試し、35個に標的への結合の兆候があり、五つの標的すべてでヒットを得ました。ただし、骨格生成時に専用のタンパク質生成モデルを使わなかったことと、全工程で不要だったことは別です。後続の配列はSolubleMPNNが提案し、候補選別には専用構造予測モデルを使用。他の配列再設計実験にも選別があります。ゼロショットで全工程を代替した証拠でも、薬の有効性の証拠でもありません。配列だけから全体構造を予測する課題は専用モデルに大きく及ばず、公開ベンチマークには記憶の影響もあり得ます。自然言語の制約を設計へ入れる可能性と、特異性・安定性・機能・安全性の検証を分ける必要があります。

### Astraによる系外惑星探索：過去の観測から候補を探すことと、惑星の確認は別

<a id="radar-exoplanet-candidates"></a>

- 出典：OpenAI / Kevin Bond / Ethan Byrd
- 情報経路：公式、ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-24
- リンク：https://openai.com/index/searching-for-distant-planets-with-astra
- 要約：Kevin BondはCodexでコードを作り、約10万個の恒星のKeplerアーカイブを分析しました。Ethan ByrdはAstraで約1900万個の恒星の公開観測データを調べています。画像から惑星を言い当てるのではなく、既存手法を調べ、探索プログラムを書き、周期的な明るさの低下を抽出して候補を検査する流れです。SETI Instituteの天文学者による独立探索はBondと同じ二つの信号を検出しましたが、信号への裏付けが増えた段階です。Byrdが提出した候補も追加分析待ちです。連星の食や望遠鏡内の温度変化でも減光は生じ得るため、追加観測、統計分析、研究発表が必要です。市民による探索能力、信号の再検出、惑星の存在確認を区別し、処理した恒星の数を発見数と混同してはいけません。

### 歴史研究の一例：モデルが作者仮説を出し、研究者が取り寄せた資料で検証

<a id="radar-history-archive"></a>

- 出典：Mark Humphries / Generative History
- 情報経路：ブログ
- エビデンス区分：著者の実測
- 初出日：2026-11-24
- リンク：https://generativehistory.substack.com/p/gpt-62-astra-solves-a-historical
- 要約：歴史学者Humphriesは、イェール所蔵の1808年の匿名旅行画帳を公開前のGPT-6.2 Astraに調べさせました。著者の記録では、モデルは約22分でChabotを作者とする仮説と、取り寄せて検証できる旅行日記の所在を提案しました。決め手はその後の人の作業です。著者が資料を請求し、筆跡と旅程を比較して、対応する景色を描いたとの日記の記述を見つけました。モデルは散在する手掛かりを結んで検証可能な仮説を出し、人と資料機関が未取得の史料を確認しています。専門家が主導した単一事例であり、統制された歴史研究ベンチマークではありません。22分は資料取得と検証までの総時間ではなく、モデルの推論過程や職業の将来に関する著者の説明も判断として区別すべきです。

<!-- radar-visual:chabot-diary -->
[![旅行日記36〜37ページのスキャン。右ページ冒頭に絵を描いたとの記述がある](<https://substack-post-media.s3.amazonaws.com/public/images/3308b848-1190-43ea-a105-f7b2878a688a_2000x1208.jpeg>)](<https://substack-post-media.s3.amazonaws.com/public/images/3308b848-1190-43ea-a105-f7b2878a688a_2000x1208.jpeg>)

*右ページ冒頭には作画したとの記述が見えます。著者が後から取り寄せた日記であり、モデルが生成した証拠ではありません。日付、場所、筆跡、対応する絵を照合して、探索上の仮説を史料で裏付けます。この画像だけで作者帰属の全論証に代わるわけではありません。 画像出典：[Generative History / Mark Humphries · Lafayette Microfilm Collection, Special Collections, Cleveland State University](https://generativehistory.substack.com/p/gpt-62-astra-solves-a-historical)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:chabot-diary -->

### Simonの能力の転換点回顧：コード生成の先では、継続的な行動と人の判断が課題

<a id="radar-inflection-reflection"></a>

- 出典：Simon Willison
- 情報経路：ブログ
- エビデンス区分：見解・推論
- 初出日：2026-11-24
- リンク：https://simonwillison.net/2026/Nov/24/llm-inflection-points/
- 要約：Simonは、安定したコーディング、明確な目標とツールの下での継続的な作業、さらに比較的複雑なゲームを制作して実際に遊ぶまでの体験を振り返りました。能力向上は委任の仕方を変えても、目標を実行する価値、成果物の面白さ、許可すべき権限までは自動的に決めません。登場するモデルや時期、ゲームの感想は個人の履歴と主観であり、当日の新製品一覧や同一条件の順位ではありません。実務では、観察できる完了条件があるか、ツール権限とフィードバックが十分か、どの最終判断を人が残すかが重要です。長時間動けるだけで、自律的な作業が信頼できるとは言えません。

## 構築と運用

### KVキャッシュを考慮したルーティング：前半の再計算を減らし、混雑も避ける

<a id="radar-kv-routing"></a>

- 出典：Daily Dose of Data Science · Avi Chawla
- 情報経路：Newsletter、ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-25
- リンク：https://blog.dailydoseofds.com/p/kv-cache-aware-load-balancing-clearly
- 要約：この解説は、順番に振り分ける方式や最短の待ち行列だけを見る方式が、再利用可能なKVキャッシュを逃す理由を示します。同じ長い接頭辞を計算済みのworkerへ送ればprefillを減らせますが、最も多く命中する副本は混雑しているかもしれません。そのため未キャッシュ部分の計算と待ち時間の両方を見積もり、最も熱いノードへ集中させない設計が必要です。ブロックの識別には先行文脈が含まれ、前のブロックを変えると後続も同じ接頭辞として扱えなくなります。キャッシュの追加・退避イベントでルーターの状態を更新します。小さな整数のコストは説明例で、ミリ秒の実測ではありません。また、既存キャッシュのある場所を選ぶ仕組みと、KVテンソルを他機へ転送する仕組みは別です。固定のツール説明を先頭に置くと再利用の機会は増やせても、全負荷での高速化は保証されません。

<!-- radar-visual:kv-cache-wait -->
[![接頭辞キャッシュと長い列がある副本A、キャッシュなしで短い列の副本Bの待機・計算時間の比較](<https://substack-post-media.s3.amazonaws.com/public/images/c4effe15-0c49-4d33-bf85-72e96c1c74ef_2528x1696.jpeg>)](<https://substack-post-media.s3.amazonaws.com/public/images/c4effe15-0c49-4d33-bf85-72e96c1c74ef_2528x1696.jpeg>)

*下の時間帯を見ると、左はprefillを減らしても長い待機で相殺され、右は接頭辞を再計算しても先に終わり得ます。キャッシュの利得と混雑の関係を説明する図で、実サーバーの遅延測定ではなく、常に未キャッシュ副本を選ぶという意味でもありません。 画像出典：[Daily Dose of Data Science / Avi Chawla](https://blog.dailydoseofds.com/p/kv-cache-aware-load-balancing-clearly)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:kv-cache-wait -->

### 継続追跡 · Agent Lake：軌跡と成果の関連付けから、保存・検索・修正の道具立てへ

<a id="radar-agent-lake"></a>

- 出典：LangChain / LangSmith
- 情報経路：公式、ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-24
- リンク：https://www.langchain.com/blog/the-agent-lake
- 要約：以前のtraceとPR成果を結び付けるコスト分析に続き、今回は保存と知的な計算を組み合わせたAgent Lakeの製品体系を示しました。SmithDBが実行軌跡を保存し、オンライン評価は事前に定めた指標を確認、AI Searchは後から生じた問いや条件の組み合わせで検索します。すべての評価を先に設計する必要はないという方向です。Insightsは利用傾向と失敗を集約し、Engineは修正PRを提案してテスト・評価・人のレビューにつなげます。SmithTuneは良好な軌跡によるモデル調整と結果比較を試みます。今回の増分は観察データから検索・修正・訓練までの道具立てで、単一の総合点ではありません。利用者の反応、PRマージ結果、評価モデルの点数は出所を区別すべきです。メーカーの製品説明であり、内部評価や顧客談はすべてのチームの便益の証明ではありません。

<!-- radar-visual:agent-lake-flow -->
[![本番エージェントのtraceがSmithDBへ入り、評価・検索と分析自動化へ分岐し、改善を本番へ返す流れ](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b0512f552f4543358bae21f_agent-lake-flow-hires.png>)](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b0512f552f4543358bae21f_agent-lake-flow-hires.png>)

*本番の軌跡が保存層へ入り、右側のオンライン評価・検索とInsights/Engine/SmithTuneなどへ分かれ、改善を本番へ返します。製品体系のデータとフィードバック経路であり、高い評価点が業務成功を意味したり、修正の人手レビューが不要になったりするわけではありません。 画像出典：[LangChain / LangSmith](https://www.langchain.com/blog/the-agent-lake)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:agent-lake-flow -->

### Microduckの障害物回避：歩行方策を固定し、感知制御層を訓練して監督下で実機へ

<a id="radar-microduck-navigation"></a>

- 出典：NVIDIA / Hugging Face team blog
- 情報経路：ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-24
- リンク：https://huggingface.co/blog/nvidia/microduck-obstacle-avoidance
- 要約：この実装解説は既存の歩行方策を固定し、別の回避方策が頭部ToFの距離グリッドと機体状態を読み、操作者が要求した速度をより安全な旋回指令へ変え、歩行方策が関節動作を作る構成です。Isaac Labで障害配置やセンサーノイズ、遅延を変えて訓練し、配備時も元の歩行方策を組み合わせます。底層制御器を自由に交換できるわけではありません。実機がコーンを回避する映像に加え、まず機体を動かさずデータ経路を検査し、その後に操作者監督下で低速走行する手順を示します。スティックを戻す停止、近距離ブレーキ、古いセンサーデータでの停止を残しています。実行するactorは実機で得られる入力だけを使い、追加の模擬状態は訓練時のcriticだけに与え、配備時には不要です。実演は任意の障害環境での安全保証ではありません。

<!-- radar-visual:microduck-layouts -->
[![四つの模擬場面でロボットと緑の目標の間の箱、コーン、ごみ箱、仕切りを並べ替えている](<https://cdn-uploads.huggingface.co/production/uploads/6847ab8c06094fa4afb6ee38/uesbJUW3FYJxujnhTMbxN.png>)](<https://cdn-uploads.huggingface.co/production/uploads/6847ab8c06094fa4afb6ee38/uesbJUW3FYJxujnhTMbxN.png>)

*四つの場面で機体から緑の目標までの障害配置を比べます。固定経路の暗記を避けるため、訓練時に配置を変えています。模擬訓練の場面であり、実機の成功率を表す四試行ではなく、配置のランダム化だけで現実の安全性を保証しません。 画像出典：[NVIDIA / Hugging Face team blog](https://huggingface.co/blog/nvidia/microduck-obstacle-avoidance)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:microduck-layouts -->

### Datasette Charts 0.2a0：チャットで作ったグラフを人が変えると、その状態もモデルへ戻る

<a id="radar-datasette-charts"></a>

- 出典：Simon Willison
- 情報経路：ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-24
- リンク：https://simonwillison.net/2026/Nov/24/datasette-charts/
- 要約：Simonはチャットで#statsから表を選び、sqlite-utilsのダウンロード数の時系列グラフを要求しました。エージェントは会話内にグラフを作り、グラフ作成画面をパネルで開きます。利用者が手でdatasetteのダウンロード数へ切り替えると、エージェントも更新を把握して新しいグラフを説明できました。関連するDatasette Agent 0.7a1ではパネル内のフラグメント移動なども修正されています。グラフを一度作って終わるのでなく、人が可視化ツールで直接変更した状態を返す経路が加わる点が重要です。ただし初期alphaプラグインの作者実演であり、データの正しさ、全プラグインとの互換性、意思決定に使える品質を一度の流れから推定してはいけません。出所、クエリー、表現の確認は残ります。
