---
title: "AIレーダー日報：2026-12-02"
date: 2026-12-02
category: radar
cadence: daily
radarFormat: 2
lang: ja
plainSummary: "AmazonがErgoの重みを公開。モデル提供事業者の一部には追加契約が必要だ。AWSのRubin正式提供、Ariesの5億米ドル調達、同じモデルで成功率が変わる事例も取り上げる。"
coverImage: /images/radar/daily-ai-radar-2026-12-02.ja-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-02.ja.mp3
audioDuration: 1282
audioSize: 10256971
audioNotice: 音声は本号の日本語本文をもとにNotebookLMが生成しました。
draft: false
tags: []
---

対象期間：2026-12-01 12:00から2026-12-02 12:00まで（日本時間、開始を含まず終了を含む）。

## 今日の重要な変化

- [AmazonがErgoの重みを公開。別途契約が必要かは売上規模と第三者への提供方法で決まる。](#radar-amazon-ergo)
- [AWSがRubin搭載の2製品を正式提供。2.3倍と2.6倍はそれぞれ別の旧機種と比べたGPU演算性能だ。](#radar-ec2-rubin-ga)
- [Ariesが5億米ドルを調達。ソフト会社を買収し、既存顧客が使う製品にAIを組み込む。](#radar-aries-growth-financing)

## プロダクトと実際の導入

### AmazonがErgoの重みを公開、別途契約が必要な事業者は？

<a id="radar-amazon-ergo"></a>

- 出典：Amazon
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-01
- リンク：https://www.aboutamazon.com/amazon-ergo
- 要約：Amazonは開発作業やエージェント向けのErgoを公開した。専門家混合型のモデルで、総パラメータは1兆1,000億、1トークン当たり約550億が働く。重みをすべて保存する容量は総数から見積もる必要がある。[ライセンス第3条](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md)では、利用者または関連会社がモデル提供事業を営み、連続するいずれかの12カ月で合算総収入が2,000万米ドルを超える場合、その事業でErgoや改変版の推論・微調整を第三者に提供する前にAmazonとの書面契約を求める。ここでいうモデル提供事業では、第三者がAPIやホスト型のエンドポイント経由で入力や学習データの少なくとも一方を管理し、出力を受け取る。社内利用、研究、モデル提供事業に当たらない自社製品の機能はこの追加契約の対象外だが、ほかの条件は残る。

### Shared Kiro Crewで担当者が離席してもチームが作業を引き継げる

<a id="radar-kiro-shared-crew"></a>

- 出典：Amazon / Kiro
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-30
- リンク：https://www.aboutamazon.com/news/aws/kiro-crew-shared-ai-agent-enterprise
- 要約：開発者が依存ライブラリの更新を任せ、退勤後に作業が止まったらどうするか。Amazonが米国時間11月30日夜に発表したShared Kiro Crewでは、権限のある同僚が進捗を見て指示を補い、共有スキルのファイルを読み、修正し、使わなくすることもできる。各作業環境は独自のIDと予算を持つ。[Kiroの説明](https://kiro.dev/blog/crew-for-teams/)によると、個人のチャットの記憶は共有の記憶と分かれ、一人の好みがそのままチームの規則にはならない。

### OpenAIとAWSが提携を拡大、マネージドエージェントは公開プレビュー

<a id="radar-openai-aws-defensive-workflow"></a>

- 出典：OpenAI / AWS
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-01
- リンク：https://openai.com/index/openai-aws-reinvent-2026/
- 要約：OpenAIとAWSはAmazon Bedrock上での企業導入に向け、対象顧客へのクレジットや両社の技術支援を発表した。Amazon Bedrock Managed Agents for OpenAIは公開プレビューに入ったが、GPT-6.2 Cyberは発表時点で提供予定にとどまる。ソフトウェア保守の例では、担当者がCodexで修正案とテスト結果を確認し、取り込むかどうかを決める。各製品の提供段階と利用条件は異なる。

### 三菱UFJ、AIの主要な調達先の一つにAWSを選定。電話窓口は法人向けから

<a id="radar-mufg-aws-banking"></a>

- 出典：Amazon Web Services / MUFG
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-01
- リンク：https://press.aboutamazon.com/aws/2026/12/mufg-works-with-aws-to-drive-transformation-toward-an-ai-native-financial-group-where-all-employees-use-ai-to-accelerate-generative-ai-adoption
- 要約：三菱UFJフィナンシャル・グループはAIの主要な調達先の一つにAWSを選んだ。三菱UFJ銀行の海外業務の企画部門はすでにAWSとエージェントの基盤を構築し、数千ページに及ぶトランザクションバンキングの資料から業務の流れを抽出して知識グラフで可視化している。一方、2,500席のコンタクトセンターでは、法人顧客向けから段階的にAmazon Connect Customerを導入する計画だ。2,500はセンターの席数で、AIを導入済みの席数ではない。

### 検査場の数で混雑はどう変わるか。空港設計でCopilotを活用

<a id="radar-daa-airport-flow"></a>

- 出典：Microsoft / daa International
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-01
- リンク：https://news.microsoft.com/source/emea/features/designing-tomorrows-airport-journeys-with-the-help-of-microsoft-copilot/
- 要約：Microsoftによると、空港コンサルティング会社のdaa Internationalは、ベトナムのザービン国際空港の計画にCopilotとCopilot Studioを使っている。技術者は検査場の数などを変え、人が滞りそうな場所を可視化して顧客に選択肢を示す。顧客に助言する前には専門家が計算を一つずつ確認する。ここで比較しているのは設計案で、開港後の所要時間を測った結果ではない。

## 産業とガバナンス

### カリフォルニア州、ChatGPT Enterpriseの調達条件を公表。利用者ごとの月額基本料を免除

<a id="radar-california-sites-chatgpt"></a>

- 出典：California Department of Technology
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-01
- リンク：https://www.cdt.ca.gov/newsroom/2026/12/california-department-of-technology-advances-responsible-generative-artificiai-intelligence-adoption-across-state-government/
- 要約：米カリフォルニア州技術局は、州の共同調達基盤SITeSを通じてOpenAIと結んだ契約の条件を公表した。州や地方の行政機関がChatGPT Enterpriseを使う場合、利用者ごとの月額基本料は免除され、従量料金は半額になる。最低利用人数や最低支払額の定めはない。小規模な部署でも少人数で試せるが、使った分の費用はかかる。州の各部局は生成AIを導入する前にリスクを評価し、その程度に応じて審査を受ける。

### AWS、NVIDIA Rubin搭載のEC2 P7を正式提供

<a id="radar-ec2-rubin-ga"></a>

- 出典：NVIDIA / AWS
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-01
- リンク：https://blogs.nvidia.com/blog/aws-vera-rubin-general-availability-amazon-ec2-agentic-physical-ai/
- 要約：NVIDIAとAWSはEC2 P7-VeraRubin UltraServerとP7-Rubinインスタンスの正式提供を発表した。公称GPU演算性能は前者が従来のP6e-GB300 UltraServerの2.3倍、後者がP6-B300インスタンスの2.6倍で、比べている製品が違う。学習や推論を移すチームにとって気になる応答時間や推論単価は、この倍率だけでは決まらない。モデルや同時実行数、利用料金も関わる。

### Hut 8がAIデータセンターの18年契約を公表、基本期間で72億米ドル

<a id="radar-hut8-ai-campus-lease"></a>

- 出典：Hut 8 / SEC
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-01
- リンク：https://www.sec.gov/Archives/edgar/data/1964789/000110465926133026/tm2630922d1_ex99-1.htm
- 要約：Hut 8は、社名を明かしていない先端AIモデル開発企業と18年のデータセンター賃貸契約を結んだと発表した。基本期間の契約総額は72億米ドルで、基本賃料の年3％引き上げを含む。約200 MWは、既に送電網に接続され通電している施設の受電容量を指す。同社はAIデータセンターの整備を初めて自社で手がけ、2027年第2四半期の完了を目指す。契約総額は計上済みの売上ではなく、電力容量が確保されていてもGPUが今すぐ使えるわけではない。

### Ariesが5億米ドルを調達、既存顧客を持つ企業向けソフト会社の買収に充当

<a id="radar-aries-growth-financing"></a>

- 出典：Aries Global / PR Newswire
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-01
- リンク：https://www.prnewswire.com/news-releases/aries-global-raises-500-million-from-general-catalyst-to-acquire-technology-businesses-and-transform-them-with-ai-302952991.html
- 要約：ロンドンのAries GlobalはGeneral CatalystのCustomer Value Fundが主導する5億米ドルの成長資金を調達したと発表した。既存顧客と長期の関係を持つ企業向けソフト会社を買収し、技術者を送り込んで製品やサービスにAIを組み込む。買収先は長期保有する方針で、資金の一部は既存事業の改良にも充てる。5億米ドルは調達額で、買収済みの金額や改善後の利益ではない。

### 同じ自動化が社内に32通り。どれを残すか

<a id="radar-every-ai-ambassadors"></a>

- 出典：Every / Natalia Quintero
- 情報経路：Newsletter、ブログ
- エビデンス区分：見解・推論
- 初出日：2026-12-01
- リンク：https://every.to/p/what-ai-ambassadors-need-from-their-leaders
- 要約：Everyのコンサルタントは、ある会社で同じ自動化が32通り作られていたと報告した。まず各部門の業務、責任者、時間のかかる工程を洗い出し、同じ実務を複数の案に任せて比べる。安定していて他部署でも使える案を残し、例外を誰が確認するか決めてから広げるという提案だ。32という数字は一社の事例で業界平均ではない。連載はJiraの協賛で、編集には関与していないと記されている。

## 能力とエビデンス

### DR Tulu 2は模擬検索環境で調査エージェントを訓練

<a id="radar-dr-tulu2-simulated-research"></a>

- 出典：Ai2 / AllenAI
- 情報経路：ブログ
- エビデンス区分：著者の研究
- 初出日：2026-12-01
- リンク：https://huggingface.co/blog/allenai/dr-tulu2
- 要約：Ai2は40億パラメータのDR-Tulu2-4Bと、学習環境を組み立てるDR-Anythingを公開した。文書や設問、採点基準と一緒に紛らわしいページもローカルに置き、検索語の見直し、本文の確認、無関係な情報の除外を学ばせる。実験での検索API費用は模擬環境が17.52米ドル、実際のウェブ検索が4,548米ドルだった。学習全体の費用ではない。比較したオープンな調査エージェントの中で10項目中9項目が首位だったが、使えるページ要約機能などには違いがある。

<!-- radar-visual:dr-anything-environment -->
[![カピバラの問いを種に、事実収集、設問と採点項目の作成、ページ拡張を経て三要素のローカル学習環境を作るDR-Anything](<https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/yxcwV102u-L9aGm0FXy6G.png>)](<https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/yxcwV102u-L9aGm0FXy6G.png>)

*四段階の矢印をたどると、証拠収集、設問と採点項目の作成、紛らわしい検索ページの追加へ進みます。下段の文書群、BM25検索器、設問と検証器が学習環境を構成します。35回の検索や20項目の採点基準は、このカピバラの例だけの数値です。 画像出典：[Ai2 / DR Tulu 2](https://huggingface.co/blog/allenai/dr-tulu2)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:dr-anything-environment -->

### NVIDIAのModel Risk Bench、リスク低減と正当な依頼の拒否を見比べる

<a id="radar-nvidia-model-risk-bench"></a>

- 出典：NVIDIA
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-01
- リンク：https://blogs.nvidia.com/blog/open-model-risk-management-framework/
- 要約：NVIDIAはMicrosoftと設計したリスク分類と評価指針を基にModel Risk Benchを発表した。データ保護、人とAIの関わり、偏りなどを扱う。別にArtificial Analysisは一部の手法を自社のSafety Indexに取り入れ、まずサイバーセキュリティとコンテンツに関して、有害な依頼と正当な依頼の両方を試す。両者の対象範囲は同じではない。危険な依頼を何件止めたかだけでは、通常の作業まで拒むようになったかは分からない。

### DeepMindがCellGemmaを公開、細胞ごとの応答の差に着目

<a id="radar-cellgemma-cell-response"></a>

- 出典：Google DeepMind
- 情報経路：公式、ブログ
- エビデンス区分：著者の研究
- 初出日：2026-12-01
- リンク：https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
- 要約：Google DeepMindは研究用モデルCellGemmaを公開した。学習データは5億6,400万を超える細胞状態に及ぶという。着目したのは全体に共通する平均的な変化よりも、どの細胞の応答が平均から外れるかだ。研究者が次に調べる違いを考える手掛かりになる。報告されたのは実験室での概念実証で、患者への有効性や安全性を示すものではない。

### DeepMind、引用文献の実在確認と主張の裏づけを分けて検証

<a id="radar-deepmind-citation-checker"></a>

- 出典：Google DeepMind
- 情報経路：公式、ブログ
- エビデンス区分：著者の研究
- 初出日：2026-12-01
- リンク：https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/
- 要約：DeepMindはAntigravityの研究文献プラグインにCitation Checkerを追加した。参考文献が実在し書誌情報が一致するかを照合したうえで、引用先の原文が論文中の主張を裏づけているかを調べる。最初の照合は論文17本、参考文献969件で評価し、問題が疑われた8本をあらかじめ含めた。Gemini 4 Argonで書誌情報の不一致などを検出した際の適合率は90.2％、再現率は70.1％。この数字は、引用先が主張を裏づけるかどうかの成績ではない。

### T-Decision-1が候補に割り振る確率をどう読むか

<a id="radar-t-decision-1-choice-models"></a>

- 出典：T-Tech
- 情報経路：ブログ
- エビデンス区分：著者の研究
- 初出日：2026-12-01
- リンク：https://huggingface.co/blog/t-tech/t-decision-1
- 要約：T-Techは8億から270億パラメータまで5種類のT-Decision-1を公開した。ChoiceとScoreでは2～256の選択肢や段階を指定できる。選べるラベルの間だけで確率を割り振るため、例えば候補を二つから五つに増やせば同じラベルの確率も変わり得る。判定の理由は示さない。自動承認の基準にするなら、自社の正解付きデータで確率と実際の正解率が対応するか確認する必要がある。

## 構築と運用

### 同じモデルで成功率が19％、27.9％、52.8％。違うのは何か

<a id="radar-cuga-vakra-configurable-harness"></a>

- 出典：IBM Research / CUGA
- 情報経路：ブログ
- エビデンス区分：著者の研究
- 初出日：2026-12-01
- リンク：https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra
- 要約：IBMはGPT-OSS-120Bを固定し、VAKRAの複数段階の課題を解かせた。最初のCUGAは成功率19％、比較用のLangGraph ReActは27.9％。CUGAで似た機能の候補を絞り、ツールを一つずつ呼んで結果を見てから次に進み、出力形式と再試行の条件も整えると52.8％になった。初版との差は33.8ポイント、別の比較実装との差は24.9ポイントだ。各条件の実行は一度で、三つの変更それぞれがどこまで効いたかは分からない。

### Datasetteが大きなCSVを分割して取り込み、長い整数や郵便番号を保護

<a id="radar-datasette-streaming-csv"></a>

- 出典：Simon Willison / Datasette
- 情報経路：ブログ、GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-12-01
- リンク：https://simonwillison.net/2026/Dec/1/datasette-2/
- 要約：モデルの評価データでは、サンプル番号が一桁変わるだけで出力と設問の対応が崩れる。[Datasette 1.0a46](https://github.com/simonw/datasette/releases/tag/1.0a46)は1 MBを超えるCSVとTSVをブラウザーで順に読み、分割して登録する。JavaScriptによる64ビット整数の丸めや郵便番号の先頭のゼロが消える問題にも対処した。先頭100行をプレビューし、1,000行から型を推定する。まだアルファ版で、JSONは従来どおり一括読み込み、上限50 MBだ。

### モデル名にある総パラメータ数、使用数、量子化形式は何を表すか

<a id="radar-llm-filename-memory-budget"></a>

- 出典：Daily Dose of Data Science
- 情報経路：Newsletter、ブログ
- エビデンス区分：著者の説明
- 初出日：2026-12-01
- リンク：https://blog.dailydoseofds.com/p/how-to-actually-read-an-llms-name
- 要約：Ergoは1トークンに550億パラメータしか使わないのに、なぜ保存時には総数を見るのか。Daily Dose of Data Scienceは別のモデルのファイル名を例に説明した。重み全体の容量を左右するのは総数で、一回の計算に関わるのはその一部だ。Q4は4ビット量子化の総称で、実際には倍率の情報や高い精度を残す箇所もある。GGUFは格納形式だ。重みを読み込めても、長い文章を扱うには中間結果や文脈を保持するメモリが別に要る。

<!-- radar-visual:llm-filename-layers -->
[![Qwenの例でモデルを青、UD-Q4_K_Mの重み表現を紫、GGUF形式を茶色で区切ったファイル名の図](<https://substack-post-media.s3.amazonaws.com/public/images/e524de5c-d5e7-48ed-a426-f25050f44fc1_1500x760.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/e524de5c-d5e7-48ed-a426-f25050f44fc1_1500x760.png>)

*三つの括弧は「どのモデルか」「重みをどう保存するか」「どのファイル形式か」を分けています。同じモデルにも複数のファイル容量があります。GGUFは量子化精度ではなく、Q4も全重みが厳密に4ビットという意味ではありません。ファイル容量だけでは実行時の総メモリを見積もれません。 画像出典：[Daily Dose of Data Science](https://blog.dailydoseofds.com/p/how-to-actually-read-an-llms-name)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:llm-filename-layers -->

## 深掘り

### Gemini APIの古いモデル名で、どのモデルが呼び出されるか

<a id="radar-gemini-api-routes-pricing"></a>

- テーマ：構築と運用
- 出典：Google AI Studio
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-01
- 正確な時刻：未確認
- 確認日：2026-12-02
- リンク：https://aistudio.google.com/docs/changelog#12-01-2026
- 要約：Googleは12月1日付の更新履歴で、Gemini APIの2.5 Proへのリクエストを3.8 Flashへ、2.5 Flashへのリクエストを3.5 Flash-Liteへ振り替え、移行先の料金を適用すると説明した。12月15日にはArgon宛ての処理をCarbonへ切り替える予定だ。両者の標準料金は100万トークン当たり入力4米ドル、出力20米ドルで同じだが、Carbonは複雑な課題で推論トークンを多く使うことがある。移行の影響を見積もるには、単価に加え、実際の出力量と応答時間も確かめたい。

### Pinterestは大きなモデルの判断を検索の応答にどう生かしたか

<a id="radar-pinterest-search-teacher-student"></a>

- テーマ：プロダクトと実際の導入
- 出典：ByteByteGo / Pinterest Engineering
- 情報経路：Newsletter、ブログ、論文
- エビデンス区分：著者の説明
- 初出日：2026-12-01
- リンク：https://blog.bytebytego.com/p/how-pinterest-built-llm-powered-search
- 要約：12月1日のByteByteGoの解説は、Pinterestの[2024年の論文](https://arxiv.org/abs/2410.17152)と[2025年の技術記事](https://medium.com/pinterest-engineering/improving-pinterest-search-relevance-using-large-language-models-4cd938d4e892)を読み直したものだ。教師モデルはオフラインで検索語や画像の説明を読み、関連度を5段階の確率分布で示す。その約3,000万件のラベルで軽量モデルを学習させ、実際の検索では後者が順位を決める。元の実験ではnDCG@20が2.18％改善した。大きなモデルを毎回は呼ばず、どの時点で計算量を負担するかを考える参考になる。

<!-- radar-visual:pinterest-online-student -->
[![Pin、検索語、テキスト一致の特徴を埋め込み層とMLPへ入れ、五段階の関連度を教師LLMの予測に合わせる図](<https://substack-post-media.s3.amazonaws.com/public/images/e65844f3-bf2a-495b-b2db-80971c5b0728_2662x1408.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/e65844f3-bf2a-495b-b2db-80971c5b0728_2662x1408.png>)

*下から上へ、オンラインの生徒モデルがPin、検索語、両者の一致特徴から五段階の関連度を出します。右の教師は学習目標を提供し、交差エントロピーは学習時の二つの分布を結びます。検索のたびにLLMを呼ぶ図でも、2026年に新規導入したシステムの測定図でもありません。 画像出典：[ByteByteGo / Pinterest](https://blog.bytebytego.com/p/how-pinterest-built-llm-powered-search)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:pinterest-online-student -->

### Gemini 4の評価。テストを通った修正を開発者は採用するか

<a id="radar-gemini4-posttraining-interview"></a>

- テーマ：能力とエビデンス
- 出典：Latent Space / Google DeepMind
- 情報経路：ポッドキャスト
- エビデンス区分：見解・推論
- 初出日：2026-12-01
- リンク：https://latent.space/p/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero/
- 要約：12月1日公開のLatent Spaceのインタビューで、DeepMindの担当者は能力、振る舞い、使いやすさを分けて考えた。コードならテストの合格だけでなく、同じツールの呼び出しを繰り返さないか、制限時間に収まるか、開発者がその修正を採用したいかも問う。AI Engineer CODEで事前収録した時点でNeonは未発表だった。番組にはJira、会議にはDeepMindが協賛している。開発者の考え方を聞く内容で、新モデルの独立評価ではない。

### Pythonの型チェッカーty 1.0、既存の問題を抱えるコードにどう導入するか

<a id="radar-ty-python-stable"></a>

- テーマ：構築と運用
- 出典：Astral
- 情報経路：ブログ
- エビデンス区分：プロジェクト説明
- 初出日：2026-12-01
- 正確な時刻：未確認
- 確認日：2026-12-02
- リンク：https://astral.sh/blog/ty-1.0
- 要約：AstralがRustで開発したPython用の型チェッカー兼言語サーバー、tyが1.0になった。大規模なコードでは既存の問題を基準として記録し、新たに生じたエラーを先に直せる点が役に立つ。OpenAIの報告では移行後の検査速度は中央値で24倍、ピークメモリは73％減った。数百万行に及ぶ同社のPythonコードでの結果で、ほかのプロジェクトにそのまま当てはまるとは限らない。公開日は12月1日で、時刻の記載はない。

### 格子暗号の新しい数学的成果と実用上の安全性にはどれだけ差があるか

<a id="radar-lattice-cryptography-formalization"></a>

- テーマ：産業とガバナンス
- 出典：Anthropic / Cryptography Incident Review Group
- 情報経路：GitHub、ブログ
- エビデンス区分：著者の研究
- 初出日：2026-11-30
- 正確な時刻：未確認
- 確認日：2026-12-02
- リンク：https://cirg.org/statements/1/
- 要約：暗号分野の評価組織CIRGは11月30日、Anthropicの格子問題に関する研究を検討した。新しい数学的成果は、特定の条件で問題の規模を大きくした際の計算量の増え方に関わる。ただしCIRGによると、現在のML-KEMとML-DSAのパラメータでは、実行困難な従来法をさらに上回る資源が必要で、耐量子暗号への移行を止める理由にはならない。[形式証明の資料](https://github.com/anthropics/formal-math/tree/main/lattices)には証明した命題と論文の記述の差も記されている。理論的な傾向、証明の範囲、現実のリスクを分けて読める事例だ。
