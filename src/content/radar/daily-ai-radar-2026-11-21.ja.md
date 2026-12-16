---
title: "AIレーダー日報：2026-11-21"
date: 2026-11-21
category: radar
cadence: daily
radarFormat: 2
lang: ja
draft: false
tags: []
description: "Anthropicの公募・売り出しと私募の決済、日本の小売実証、文書抽出の根拠をたどる手掛かり。"
coverImage: /images/radar/daily-ai-radar-2026-11-21.ja-infographic.webp
---

補遺｜対象期間は日本時間の2026年11月20日12時から21日12時まで。深掘りは当日の新規ニュースと区別した。

## 今日の重要な変化

- [Anthropicが決済結果を公表。会社の調達分、既存株主の売り出し、私募を分けて読む](#radar-anthropic-ipo-close)
- [ファミリーマートと富士通、AIの分析を店頭で検証](#radar-familymart-causal-pilot)
- [Textract、抽出した値と合わせて原文の位置を表示](#radar-textract-insights-ga)

## 産業とガバナンス

### Anthropicが受け渡しを完了、総額1,195億ドルの内訳は

<a id="radar-anthropic-ipo-close"></a>

- 出典：Anthropic
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-20
- リンク：https://www.anthropic.com/news/ipo-close
- 要約：Anthropicは引受会社が追加の1億4,700万株を全て購入し、公開分の株数が計11億2,700万株になったと公表した。価格は1株83ドル。公開分の総額約935億ドルのうち、会社の取り分は約916億ドルで、残りは売り出した既存株主に渡る。これとは別に7社への私募が約260億ドルある。合計約1,195億ドルは既存株主の分も含み、引受手数料などの控除前で、会社の手取り額ではない。

### OpenAIはリクエスト層とキャンペーン層で無許可蒸留に対処

<a id="radar-adversarial-distillation"></a>

- 出典：OpenAI
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-20
- リンク：https://openai.com/index/combatting-adversarial-distillation
- 要約：OpenAIが公表した防御は、敵対的訓練、入出力分類器、ツール呼び出し引数の検査、推論と会話履歴の結び付けに加え、協調アカウント網の調査・措置・他社との侵害指標共有を組み合わせる。社内の適応型評価では、過去リクエストの保護された推論を抽出する平均攻撃成功率が、旧防御のGPT-6 Astraでは54.0%、更新防御のGPT-6.2 Astraでは0.2%だったという。モデル版と防御の両方が変わる社内測定であり、単一の防御策の独立した効果とは言えない。再利用可能な攻撃詳細は開示していない。

## プロダクトと実際の導入

### ファミリーマートと富士通、環境配慮型インナーの購入を促す要因を検証

<a id="radar-familymart-causal-pilot"></a>

- 出典：富士通
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-20
- リンク：https://prtimes.jp/main/html/rd/p/000000641.000093942.html
- 要約：富士通とファミリーマートは「ファミマ!!」の店舗で、環境配慮型インナーの情報の伝え方が購買にどう影響するか調べる。販売記録とファミペイのアンケートを基に、因果AIで価格、機能、情報との接点を分析し、売り場で販促策の効果を確かめる。期間は2026年11月から2027年2月まで。発表したのは実証計画で、商品自体の排出削減率をAI導入による販売増加率と読むことはできない。

<!-- radar-visual:fujitsu-causal -->
[![データから得た関係と、言語モデルが補った中間要因](<https://prcdn.freetls.fastly.net/release_image/93942/641/93942-641-cf8cd9f2439347d747c70c05e9997523-3077x1093.jpg>)](<https://prcdn.freetls.fastly.net/release_image/93942/641/93942-641-cf8cd9f2439347d747c70c05e9997523-3077x1093.jpg>)

*右図では a から d へ向かう実線の横に、h と i を経由する紫の破線が加わる。これはモデルが挙げた仮説で、実際に購入に影響したかは別途確かめる必要がある。 画像出典：[富士通](https://prtimes.jp/main/html/rd/p/000000641.000093942.html)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:fujitsu-causal -->

### 楽天調査、企画職のAI利用率と経験者が感じた効果を区別

<a id="radar-rakuten-planning-ai"></a>

- 出典：楽天インサイト
- 情報経路：公式
- エビデンス区分：著者の研究
- 初出日：2026-11-20
- リンク：https://corp.rakuten.co.jp/news/press/2026/1120_01.html
- 要約：楽天インサイトが7月に全国の企画職994人に尋ねると、63.1％がAIを積極的、または部分的に活用していると答えた。一方、使った経験のある775人に聞くと、67.0％が企画の質やアイデアの幅の広がりを実感していた。前者は現在の利用状況、後者は経験者の自己評価だ。母数が異なり、企画案を第三者が匿名で採点した結果でもない。

<!-- radar-visual:planning-ai-survey -->
[![回答者994人の企画業務での AI 活用状況と年代別の内訳](<https://corp.rakuten.co.jp/news/assets/img/press/2026_press_jp/1120_01/%E2%91%A0%E4%BC%81%E7%94%BB%E6%A5%AD%E5%8B%99%E3%81%AB%E3%81%91%E3%82%8BAI%E3%81%AE%E6%B4%BB%E7%94%A8%E7%8A%B6%E6%B3%81.jpg>)](<https://corp.rakuten.co.jp/news/assets/img/press/2026_press_jp/1120_01/%E2%91%A0%E4%BC%81%E7%94%BB%E6%A5%AD%E5%8B%99%E3%81%AB%E3%81%91%E3%82%8BAI%E3%81%AE%E6%B4%BB%E7%94%A8%E7%8A%B6%E6%B3%81.jpg>)

*全体の活用率63.1％は、積極的に活用する29.1％と一部で活用する34.0％の合計だ。試した程度の12.4％は含まず、この数字は効率の改善幅も表していない。 画像出典：[楽天インサイト](https://corp.rakuten.co.jp/news/press/2026/1120_01.html)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:planning-ai-survey -->

## 能力とエビデンス

### 一般化リーマン予想の証明案を公開、数学者に検証を呼びかけ

<a id="radar-grh-draft-review"></a>

- 出典：Ravi Vakil
- 情報経路：ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-20
- リンク：https://math216.wordpress.com/2026/11/20/hurried-announcement-alessandro-masullo-grh/
- 要約：Ravi Vakilは11月20日18時18分（UTC）、Alessandro Maria Masulloによる一般化リーマン予想の証明案を公開した。AIを使わずに書かれた草稿で、数カ月にわたるBrian Conradの検討を受けて修正中だという。Vakilは数学者に論証の確認、形式化、抜けの補完を求めた。草稿の公開は証明の成立を意味しない。

同じ時期に[Levent Alpöge本人の声明](https://alpo.ge/remark.pdf)も出た。本人によればClaudeと共同でリーマン予想の証明を考案し、形式化したという。Masulloの草稿とは別の論証だ。形式化したとの申告だけでは、検証器に渡した命題が元の予想と一致するかを第三者が確かめたことにはならない。

補足：Vakilは「約8時間後」と記した追記で、異なるAIモデルを使って論証の問題を指摘した人がいたこと、自身は証明方針の正しさを保証しないことを述べている。追記の時刻は確定できず、締め切り前の進展には数えない。

## 構築と運用

### Textract、1回の非同期処理で文書を分割・分類し項目を抽出

<a id="radar-textract-insights-ga"></a>

- 出典：AWS
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-20
- リンク：https://aws.amazon.com/about-aws/whats-new/2026/11/textract-insights-ga/
- 要約：AWSは米国のバージニア北部とオレゴンの2リージョンでTextract Insightsを一般提供した。複数の書類が混在するファイルを1回の非同期リクエストで分割し、項目を定義したテンプレートに沿って分類・抽出できる。各値に信頼度とページ上の位置が付くため、請求書の金額を元の箇所で確認できる。どこまで自動処理を許すかは、業務上許容できる誤差に応じて決める。

### AWS DevOps Agent、既存の調査スクリプトを実行可能に

<a id="radar-devops-agent-scripts"></a>

- 出典：AWS
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-20
- リンク：https://aws.amazon.com/about-aws/whats-new/2026/11/aws-devops-agent-adds-agent-sandboxes/
- 要約：AWS DevOps Agentにサンドボックスが加わった。チームの診断スクリプトをスキルに同梱して繰り返し実行させることも、個別の疑問に合わせてエージェントにスクリプトを書かせることもできる。遅延調査なら前者で集計条件をそろえ、後者で複数のログを突き合わせられる。結果を確認するときは両者を区別したい。実行できたことと、集計方法をチームが検証済みであることは別だ。

### 形式検証の要点はテスト回数ではなく要求を先に定式化すること

<a id="radar-formal-verification"></a>

- 出典：Latent.Space / Richard MacManus
- 情報経路：Newsletter
- エビデンス区分：見解・推論
- 初出日：2026-11-20
- リンク：https://latent.space/p/formal-verification/
- 要約：Latent.Spaceは&Truth共同創業者Clark Barrettへの取材を軸に、Lean、SMT/cvc5、複数の検証ツールを整理した。テストが到達した問題を見つけるのに対し、形式証明は実装が明示した仕様を満たすかを検査し、AIが証明構築を補助してproof assistantが各段階を確認する。これは業界インタビューと各社説明であり独立評価ではない。誤った要求を自動修正する保証もなく、仕様化、証明コスト、適用範囲が実務上の境界になる。

## 深掘り

### Inkling 2 Miniはループ層でローカル向けマルチモーダルモデルを小型化

<a id="radar-inkling-2-mini"></a>

- テーマ：能力とエビデンス
- 出典：Thinking Machines Lab
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-20
- リンク：https://huggingface.co/thinkingmachines/Inkling-2-Mini
- 要約：モデルカードによると、Inkling 2 Miniは総26.4B、物理的な有効パラメータ3.4BのマルチモーダルMoEで、24物理層の中央12層を重み共有で3回ループし、1 token当たり48回の層適用と約5.4Bの実効有効パラメータを得る。ページが示すのは11月20日までで、正確な公開時刻は未確認である。ループは計算量を増やし、ローカル速度も新しいランタイム実装とハードウェアに依存するため、有効パラメータ数だけでは実際の推論コストを表せない。

### Harness adapterは強化学習を実際のagent実行ループに戻す

<a id="radar-harness-adapters"></a>

- テーマ：構築と運用
- 出典：Hugging Face
- 情報経路：公式
- エビデンス区分：著者の研究
- 初出日：2026-11-20
- リンク：https://huggingface.co/blog/harness-adapters-at-scale
- 要約：Hugging FaceチームはPi、OpenCode、Hermes Agentの実際の実行ループ内でAsyncGRPOTrainerを使い、Qwen3.8-27B向けの専用LoRAを訓練した。課題はverifier、誤答コントロール、難易度フィルターで選別している。対応するharness、thinking設定、ベンチマーク分布では成功率が上がりツール呼び出しが減ったが、環境間の転移は部分的で、AutomationBenchの分布外300課題では多くが基準付近だった。全agentの普遍的なコスト削減とは言えず、ページが示す公開日は11月20日だけで正確な時刻は未確認である。

<!-- radar-visual:adapter-difficulty -->
[![各問を4回または8回試し、正解回数別に集計した課題数](<https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/images/difficulty-check.png>)](<https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/images/difficulty-check.png>)

*緑の棒は成功と失敗の両方が観測された課題だ。左の4回試行群では113問、右の8回試行群では58問が該当するが、母数が異なるので試行を増やすと成績が落ちるとは言えない。 画像出典：[Hugging Face](https://huggingface.co/blog/harness-adapters-at-scale)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:adapter-difficulty -->

### e-meansは小バッチEMA更新で1回のデータ走査を有効活用

<a id="radar-e-means-explainer"></a>

- テーマ：能力とエビデンス
- 出典：Daily Dose of Data Science / Avi Chawla
- 情報経路：Newsletter、論文
- エビデンス区分：見解・推論
- 初出日：2026-11-20
- リンク：https://blog.dailydoseofds.com/p/k-means-vs-e-means-clearly-explained
- 要約：Daily Doseは11月20日、11月6日投稿のe-means論文を改めて解説した。小バッチごとに指数移動平均で重心を更新し、所定の減衰率・バッチサイズ則を使い、密集したクラスタの分割で空のクラスタを定期的に復活させる。論文の10〜45倍という壁時計時間の短縮は、対象の埋め込みデータセット、GPU実装、目標損失で得た範囲である。解説日によって原研究の日付が変わるわけではなく、任意のデータ・ハードウェア・クラスタ規模で常に45倍になるという意味でもない。

[e-means の原論文](https://arxiv.org/abs/2611.09501)も参照。

### SIMはharness optimizerに「なぜ変更したか」の履歴を残す

<a id="radar-sim-memory"></a>

- テーマ：構築と運用
- 出典：Self-Improvement Memory Enables Continual Recursive Self-Improvement
- 情報経路：論文
- エビデンス区分：著者の研究
- 初出日：2026-11-13
- リンク：https://arxiv.org/abs/2611.18856
- 要約：harness adapterと併読すると、一回の訓練による適応と、最適化をまたいで引き継ぐ経験の違いが分かる。論文要旨が提案するSelf-Improvement Memoryは、繰り返し現れるharness上の問題ごとに編集をまとめ、変更理由、予測と実測結果、モデル、評価条件を記録して次の最適化へ渡す。これはタスクを解くagentの記憶ではなくharness optimizerの記憶である。要旨によると、コーディング課題で独立に10回実行し、それぞれの結果から2通りの継続最適化を比較したところ、SIMの最終スコアはharnessだけを引き継ぐ場合より平均2.36ポイント高かった。要旨の詳細だけではタスク間の普遍性を判断できず、一般結論とは言えない。
