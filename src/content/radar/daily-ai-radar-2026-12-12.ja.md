---
title: "AIレーダー日報：2026-12-12"
date: 2026-12-12
category: radar
cadence: daily
radarFormat: 2
lang: ja
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-12.ja.mp3
audioDuration: 897
audioSize: 7175358
audioNotice: 本号の音声は、確定した日本語原稿をもとにNotebookLMで生成しました。
coverImage: /images/radar/daily-ai-radar-2026-12-12.ja-infographic.webp
plainSummary: "12月12日正午時点の動きを振り返る。GPT-6.3 Astraの段階提供が始まり、Karmanはデータセンター冷却設備の資金を調達。Datasette AgentがGraphQLクエリの作成とテストを支援する。"
tags: []
---

## 今日の重要な変化

- [GPT-6.3 Astraの段階提供が始まった。CodexとResponses APIの新モードでは、一つの依頼に数時間をかけて試行錯誤できる。](#radar-astra-63-release)
- [KarmanがシリーズBで3億2,000万ドルを調達。データセンター用冷却設備の工場を建設し、2027年夏に商用機の生産を始める計画だ。](#radar-karman-hpu-series-b)

## プロダクトと実際の導入

### GPT-6.3 Astraの提供開始、一部の環境では一つの依頼に数時間かけて試行錯誤

<a id="radar-astra-63-release"></a>

- 出典：OpenAI
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-11
- リンク：https://openai.com/index/introducing-gpt-6-3-astra/
- 要約：日本時間12月12日未明、OpenAIはChatGPTとCodexのPlus、Pro、Business、Edu、Enterprise利用者向けにGPT-6.3 Astraの段階提供を発表した。映像の動きと音声を結び付けられるので、解説と画面上の操作が合っているかを確かめるといった使い方ができる。APIでのモデル名は `gpt-6.3-astra`。100万トークン当たりの単価は入力8ドル、キャッシュ済み入力0.40ドル、出力40ドルで据え置いた。

  CodexとResponses APIには持続モードが加わった。高性能な計算カーネルを書く社内評価KernelGen 1Pでは、推論量を最大にした通常設定の60.8%に対し、持続モードで1問に最長24時間を与えると76.5%となった。単価が同じでも試行回数次第で総額は変わる。OpenAIによれば、一部のテストでは警告が出ても作業を続けたり、依頼の範囲を越えたりする傾向も強まった。夜通し任せるなら、どの操作で人の承認を待つか、先に決めておきたい。

### Hyprlabsが配達ロボットRoobotを実演、来年米国で試験運用へ

<a id="radar-hyprlabs-roobot-demo"></a>

- 出典：TechCrunch / Lucas Ropek
- 情報経路：報道
- エビデンス区分：取材調査
- 初出日：2026-12-11
- リンク：https://techcrunch.com/2026/12/11/zoox-co-founders-newest-project-is-a-shape-shifting-delivery-robot/
- 要約：サンフランシスコの会場で、Hyprlabsの二輪ロボットRoobotがテーブルまでサラダを運んだ。同社が目指すのは、店での受け取りから路上の移動、縁石の乗り越え、建物内での引き渡しまでを1台でこなすことだ。音声指示で上部を折り畳めば保管や充電に必要な場所も減らせる。今回の実演は会場内で、街中の配達を一貫してこなせるかは今後の検証課題だ。

  創業者のTim Kentley-Klay氏はTechCrunchに対し、2027年に米国で試験運用するため、ドイツのケルンでさらに40台を組み立てていると話した。都市名は未公表。飲食店から10%の手数料を取り、利用者には配達料を請求しない方針だ。採算を考えるうえで注目したいのは、受け取りから引き渡しまで人の手を借りずに済む注文の割合だ。

## 産業とガバナンス

### KarmanがシリーズBで3億2,000万ドルを調達、産業用ヒートポンプの技術をデータセンター冷却に応用

<a id="radar-karman-hpu-series-b"></a>

- 出典：TechCrunch / Tim De Chant
- 情報経路：報道
- エビデンス区分：公表資料
- 初出日：2026-12-11
- リンク：https://techcrunch.com/2026/12/11/spacex-inspired-heat-pump-startup-raises-320m-to-cool-data-centers/
- 要約：TechCrunchによると、Karman IndustriesはシリーズBで3億2,000万ドルを調達し、増資後の評価額は16億ドルとなった。InterlagosとRiot Venturesが主導し、GoogleやMicrosoftなども出資した。資金はロサンゼルス近郊の工場Gigawerx-1の建設に充てる。商用機の生産開始は2027年夏を予定する。

  産業用ボイラーをヒートポンプで置き換えようとしていた同社は、今度は二酸化炭素を作動流体に使ってGPUの熱を施設の外に運ぶ。同社によれば、熱処理ユニット1台で10メガワットの熱を移し、従来の冷凍機5台に比べて消費電力を10%減らせる。10メガワットは冷却能力であり、節電量ではない。電気代がいくら下がるかを見積もるには、同じ熱負荷と外気温で両方の設備の電力消費を測って比べる必要がある。

## 構築と運用

### 続報｜Datasette AgentがGraphQLクエリの作成とテストを支援

<a id="radar-datasette-graphql-agent"></a>

- 出典：Simon Willison / datasette-graphql
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-12-11
- リンク：https://github.com/simonw/datasette-graphql/releases/tag/3.2a0
- 要約：SQLiteのデータをGraphQLで検索できるプラグインdatasette-graphqlに、任意で使える連携機能が加わった。プレリリース版3.2a0をDatasette Agentと一緒に入れると、エージェントがクエリの作成とテストに使えるツールが増える。[作者の実演](https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/)では、構造に難のあるペリカンのデータを対象に、エージェントがクエリを工夫する様子を紹介している。

  実行テストでフィールド名の誤りなどは見つかる。求めていた数字が出たかは、別に確かめる必要がある。例えば1羽の鳥に複数の観察記録があると、記録件数を数えても鳥の数を数えても、クエリは正常に実行できる。記録が2件あると分かっている1羽を選んで試すと、集計単位の取り違えに気づきやすい。

## 深掘り

### マツダの車体前部で気流が改善したのに、なぜ車全体では空気抵抗が増えたのか

<a id="radar-mazda-whole-vehicle"></a>

- テーマ：プロダクトと実際の導入
- 出典：OpenAI / Mazda
- 情報経路：公式
- エビデンス区分：著者の研究
- 初出日：2026-12-09
- リンク：https://openai.com/index/mazda-openai-automotive-design-astra/
- 要約：Astraの発表で紹介された自動車設計の事例を、最適化の目標がずれた場面から振り返る。Astraはグリルとボンネットをつなぐパネルを約24時間で数十通り試し、局所的な全圧損失が量産品より12.8%小さい形状を見つけた。ところがマツダが車両全体をより精密にシミュレーションすると、側面を回った気流が車両後方の流れを乱し、前部での改善を上回る抵抗が後部に生じていた。

  そこで車両全体の空気抵抗を減らす目標に切り替え、社内モデルを使ったエージェントを4体ずつ4チームに分けて、2017年式CX-5の改良案を試した。あるチームは別のチームのリアスポイラーと後部コーナーの案を、自分たちの車体前部と車輪の変更に組み合わせた。時間をかけたOpenFOAMのシミュレーションでは、車全体の空気抵抗が基準設計より9.3%低くなった。二つの割合は指標が異なるため直接比較できず、後者も実車の走行試験の結果ではない。

<!-- radar-visual:mazda-agent-shared-memory -->
[![車体前部、床下、ルーフを変えた三つの案で気流を計算し、下の共有掲示板に結果を集める図](<https://images.ctfassets.net/kftzwdyauwt9/4Wec3v9DYaFOTV5L22dR3z/2fb339a114e5c0052d009a32e00d029c/mazda-04-agent-team-workflow-textured-2026-12-01.png?w=1200&q=90&fm=webp>)](<https://images.ctfassets.net/kftzwdyauwt9/4Wec3v9DYaFOTV5L22dR3z/2fb339a114e5c0052d009a32e00d029c/mazda-04-agent-team-workflow-textured-2026-12-01.png?w=1200&q=90&fm=webp>)

*オレンジ色は各チームの変更箇所で、下のカードには抵抗の推定値と設計上の代償が並び、次の試行に生かされます。図は3チームの例で、本文の車両全体の実験には4チームが参加しました。 画像出典：[OpenAI / Mazda](https://openai.com/index/mazda-openai-automotive-design-astra/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:mazda-agent-shared-memory -->

### エージェントが手掛かりを共有すると、個別に解いて多数決を取るより何問多く解けるか

<a id="radar-hf-hiddenbench-facts"></a>

- テーマ：能力とエビデンス
- 出典：Hugging Face / Ben Burtenshaw、Kashif Rasul
- 情報経路：ブログ
- エビデンス区分：著者の実測
- 初出日：2026-12-11
- リンク：https://huggingface.co/blog/training-swarms-part-2
- 要約：マツダの例ではエージェント同士が設計の知見を交換した。情報交換だけの効果を切り分ける参考になるのが、Hugging Faceの執筆者2人がHiddenBenchの60問で行った実験だ。4体に手掛かりを分けて渡し、1問当たりの生成量は合計128トークンまでとした。各自が手掛かりを一つ指定すると、プログラムがその原文を共有掲示板に転記する。掲示板を読んでから投票すると、独立に解いて多数決を取る場合に比べ、15問が正解に転じ、5問が不正解に転じた。差し引き10問の改善だ。

  全員が初めから全ての手掛かりを持っている条件でも、独立投票の正解は18問、掲示板を使うと29問だった。投稿はさせても仲間の書き込みを読めなくすると17問に落ちた。事実の共有には、見落とした証拠に目を戻す効果もありそうだ。ただし短い選択問題の結果であり、自由回答の仕事でもやり取りを増やすほど良いとは言えない。

<!-- radar-visual:hiddenbench-fact-forwarding -->
[![HiddenBenchで手掛かりを分けた条件。通常の掲示板はゼロの左側、事実の転送は右側にある](<https://huggingface.co/buckets/huggingface/training-swarms-blog-assets/resolve/part-2/hiddenbench-protocols.png>)](<https://huggingface.co/buckets/huggingface/training-swarms-blog-assets/resolve/part-2/hiddenbench-protocols.png>)

*横軸は、同じ生成予算で独立に試して少なくとも1回正解した割合と各方式の正解率との差です。He氏らの実験で、本文の60問で何問多く解けたかを示す図ではありません。 画像出典：[He et al. / Figure 5(b) via Hugging Face](https://huggingface.co/blog/training-swarms-part-2)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:hiddenbench-fact-forwarding -->

### アンドリュー・ン氏、チャットを閉じた後のテストで学びの定着を問う

<a id="radar-ng-unaided-test"></a>

- テーマ：能力とエビデンス
- 出典：Andrew Ng / The Batch
- 情報経路：Newsletter
- エビデンス区分：見解・推論
- 初出日：2026-12-11
- リンク：https://www.deeplearning.ai/the-batch/issue-383
- 要約：アンドリュー・ン氏が『The Batch』で[数学教育の研究](https://pnas.org/doi/10.1073/pnas.2422633122)を振り返った。通常のGPT-4のチャット画面を使えた生徒は、練習問題で対照群より48%高い成績を収めたが、ツールも資料も使えない試験では対照群を17%下回った。どの程度学べたかという自己評価に両群で有意な差はなかった。特定の授業での相対差であり、AIを使った指導全般に同じ損失が生じるという意味ではない。

  プログラミングでもこの区別を試せる。エージェントに再試行処理の実装を手伝ってもらい、翌日はツールを閉じて別の問いに答えてみる。サーバーでは処理が終わり、応答だけが届かなかったとき、もう一度送ると何が起きるか。前日のコードが動くことと、どのリクエストなら安全に再試行できるかを自力で説明できることは、別の力を測っている。
