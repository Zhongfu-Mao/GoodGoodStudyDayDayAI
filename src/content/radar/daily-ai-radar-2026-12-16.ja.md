---
title: "AIレーダー日報：2026-12-16"
date: 2026-12-16
category: radar
cadence: daily
radarFormat: 2
lang: ja
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-16.ja.mp3
audioDuration: 1085
audioSize: 8678130
coverImage: /images/radar/daily-ai-radar-2026-12-16.ja-infographic.webp
plainSummary: "NVIDIAが一部AIチップの中国向け出荷を止めたとReutersが報道。理由と期間は不明。AllstateはAIを使ったとみられるサイバー攻撃を公表し、封じ込め措置で一部業務が中断した。Google Flowは対象のUltraユーザー向けに複数カットの動画制作機能の先行提供を順次開始した。"
draft: false
tags: []
---

## 今日の重要な変化

- [NVIDIAが現行規則では輸出可能な一部AIチップの中国向け出荷を止めたとReutersが報じた。調達側にとって、輸出できることと予定どおりに納品されることは別だ。](#radar-nvidia-china-shipments-pause)
- [Allstateは11月に見つかった異常を、AIを使ったサイバー攻撃とみている。一部業務の中断は、同社がアプリやシステムを止めたことで生じた。](#radar-allstate-incident-disclosure)
- [Google Flowが対象のUltraユーザーに先行版を順次提供。最長60秒の複数カット動画の構成、ナレーション、修正まで同じ会話で進められる。](#radar-google-flow-creative-agent)

## 産業とガバナンス

### 続報｜NVIDIA、輸出可能な一部AIチップの中国向け出荷を停止とReuters報道

<a id="radar-nvidia-china-shipments-pause"></a>

- 出典：Reuters
- 情報経路：報道
- エビデンス区分：取材調査
- 初出日：2026-12-15
- リンク：https://www.reuters.com/world/china/nvidia-halts-china-shipments-ai-chips-that-comply-with-us-export-rules-sources-2026-12-15/
- 要約：Reutersは12月15日、匿名の関係者2人の話として、NVIDIAが中国の顧客に対し、現行の米輸出規則では供給できるAIチップ4製品の出荷を一時停止すると通知したと報じた。対象にはL20、RTX Pro 5000、RTX Pro 6000Dが含まれる。停止の理由や期間は明らかになっておらず、NVIDIAは当時、コメント要請にすぐには回答しなかった。

  報じられたのは一部の製品の出荷停止で、米国による新たな輸出禁止でも、中国向けの全製品の出荷停止でもない。すでに計算資源の調達を計画している顧客にとって、規則上は供給可能でも、予定どおりの納品が保証されるわけではない。

### AllstateがAIを使ったとみられるサイバー攻撃を公表、調査は継続中

<a id="radar-allstate-incident-disclosure"></a>

- 出典：Allstate（SEC 8-K）
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-15
- リンク：https://www.sec.gov/Archives/edgar/data/899051/000089905126000166/all-20261215.htm
- 要約：米保険会社Allstateは12月15日に提出した8-Kで、11月18日以降に社内システムで不審な活動を断続的に確認し、現時点ではAIを使ったサイバー攻撃とみていると明らかにした。対応のため、同社は一部アプリを停止し、特定システムへのアクセスも遮断した。その結果、顧客対応や代理店支援、新規契約の販売業務が一時的に滞った。保険金請求の処理とロードサービスには代替手順を使った。

  調査は続いており、事案の全容や性質、影響は分かっていない。同社は現時点の情報を基に、財務状況や業績への重大な影響はなく、今後もその可能性は低いと判断している。これは調査の途中段階での会社側の見方だ。

### Manifestがシードで6,000万ドルを調達、Harbor Hubを一般提供

<a id="radar-manifest-harbor-hub-launch"></a>

- 出典：Alex Shaw（Manifest）、Latent Space
- 情報経路：X、ポッドキャスト
- エビデンス区分：公表資料
- 初出日：2026-12-15
- リンク：https://x.com/alexgshaw/status/2132898562648539598
- 要約：共同創業者のAlex Shawは、Harborプロジェクトを母体とするManifestの立ち上げと、a16zとLaude Venturesが共同で主導した6,000万ドルのシード調達を発表した。最初の製品Harbor Hubも一般提供を始めた。強化学習の環境、エージェントの試行、評価結果を一か所で管理できる。

  [Latent Spaceのインタビュー](https://latent.space/p/harbor/)では、Shawが数学の課題を例に、問題文、エージェントが作業する隔離環境、解答を採点する検証プログラムを分ける仕組みを実演した。同じ課題と採点条件で複数回の試行を比較でき、単発のデモを見るだけでは分からない違いも追える。今回発表されたのは資金調達と一般提供で、インタビューは仕組みの説明にあたる。司会のswyxはManifestへのエンジェル出資を開示している。

### GoodfireがシリーズCで2億ドルを調達、モデルの解釈可能性研究に人員と計算資源

<a id="radar-goodfire-series-c"></a>

- 出典：Goodfire、Semafor
- 情報経路：公式、報道
- エビデンス区分：公表資料
- 初出日：2026-12-15
- リンク：https://www.goodfire.com/blog/our-series-c
- 要約：GoodfireはNEAが主導し、Juniper Venturesなどが参加したシリーズCで2億ドルを調達した。同社が[Semaforに明かした](https://www.semafor.com/article/12/15/2026/goodfire-raises-200-million-in-bid-to-finally-understand-ai)調達後の企業評価額は21億ドルで、調達額とは異なる。

  資金は人員と計算資源を増やし、モデルの出力を内部の計算過程までさかのぼって説明できるか調べるために使う。長期目標の一つは、内部の信号から意図しない振る舞いを見つけ、学習段階で原因を突き止めることだ。今回の調達は研究体制の拡充であり、大規模モデルの仕組みを丸ごと解明したわけでも、既存モデルがより安全になったことを示すわけでもない。

## プロダクトと実際の導入

### Google Flowが制作エージェントを先行提供、複数カットの動画を一つの会話で

<a id="radar-google-flow-creative-agent"></a>

- 出典：Google Labs
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-15
- リンク：https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-agent-preview/
- 要約：GoogleはデスクトップWeb版のFlowで、18歳以上で利用条件を満たすGoogle AI Ultra契約者向けに、新しい制作エージェントの先行提供を順次開始した。一つの会話でカット割りを考え、映像やナレーションを生成し、編集点に音楽を合わせながら、最長60秒の複数カット動画を仕上げられる。たとえば製品紹介動画でロゴをアップロードし、カット割りを決めたあと、動画全体を作り直さずに一つのカットやナレーションのタイミングだけを変えられる。

  対象のユーザーは自動で先行版に登録され、設定から従来版に戻せる。機能や提供状況は地域などによって異なり、画像や動画の生成には引き続き通常のFlowクレジットを消費する。Googleは2027年初めに対象を広げる予定だが、現時点ではすべてのFlowユーザーが使えるわけではない。

### OpenAIの企業利用調査、上位層と中間層の利用量の差が4.9倍から8.1倍に

<a id="radar-openai-enterprise-output-tokens"></a>

- 出典：OpenAI
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-12-15
- リンク：https://openai.com/index/enterprise-ai-in-2027/
- 要約：OpenAIは、対象企業をアクティブユーザー1人当たりの出力トークン数で毎月順位付けし、上位10%と順位の真ん中に位置する10%を比較した。上位層の1人当たりの利用量を中間層と比べると、2026年5月は4.9倍、11月は8.1倍だった。月ごとにグループを組み直したOpenAI製品内の利用量の比較で、生産性や、同じ企業群の伸び率を示す数字ではない。

  同社はCodex、ChatGPT Work、Dotsをエージェント製品に分類してChatGPTと比較し、その他の製品は集計から除いた。この集計で企業の出力トークンに占めるエージェント製品の割合は、半年前の38%から11月末には76%に増えた。製品の区分は使い方の目安であり、何人の従業員がエージェントを使い、どれだけの業務が自動化されたかまでは分からない。

### Amazon Bedrock、インド国内の複数リージョンでClaude Haiku 5.5の推論に対応

<a id="radar-bedrock-haiku-india-inference"></a>

- 出典：AWS
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-15
- リンク：https://aws.amazon.com/about-aws/whats-new/2026/12/bedrock-claude-haiku-india-cris/
- 要約：Amazon Bedrockは、インドのムンバイとハイデラバードを対象とする地理的なクロスリージョン推論でClaude Haiku 5.5を提供し始めた。この方式を選ぶと推論リクエストはインド国内で処理されるが、どちらか一都市での処理が保証されるわけではない。

  データを国内で扱う要件のある公共部門や規制業種にとって、顧客対応や一括データ抽出などの導入先が増える。AWSが示したのは推論処理の地理的な範囲であり、アプリケーションのデータ処理全体が要件を満たすとは限らない。

## 能力とエビデンス

### Nemotron 3.5 Decision、エージェントの判断を選択肢の確率で返す

<a id="radar-nemotron-35-decision-model"></a>

- 出典：NVIDIA Developer Blog
- 情報経路：ブログ
- エビデンス区分：公式発表
- 初出日：2026-12-15
- リンク：https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/
- 要約：NVIDIAは80億パラメーターのNemotron 3.5 Decisionを公開し、ダウンロード提供を始めた。文章で理由を書くのではなく、判断材料、問い、候補を受け取り、選択肢ごとの確率を返す。たとえば問い合わせの処理に使うツールを選ばせ、モデルの確信度が低い依頼は、より大きなモデルや担当者に回せる。

  高速モードは判断材料を一度読んで複数の問いに答える。精度重視モードでは問いごとに材料を読み直すため、長い資料のどこに着目するかが問いによって変わる場合に向く。確率は振り分けや再確認の手がかりであり、権限の確認に代わるものでも、正しい選択を保証するものでもない。

<!-- radar-visual:nemotron-ticket-options -->
[![決済エラーの報告と緊急性を問う質問、二つの選択肢を入力し、右側に確率を棒で示すアニメーション](<https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/fig1-what-is-decision.gif>)](<https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/fig1-what-is-decision.gif>)

*左側でアプリが「はい」と「いいえ」を用意する。右側の98%は、この問い合わせでモデルが「はい」に割り当てた確率で、全件の正解率ではない。 画像出典：[NVIDIA Developer Blog](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:nemotron-ticket-options -->

### Ash、8 GB Jetsonから実機のロボットアームを制御し、シミュレーションで学んだ2作業を披露

<a id="radar-ash-jetson-sim-to-real"></a>

- 出典：Multiverse Computing（Hugging Face）
- 情報経路：ブログ
- エビデンス区分：著者の実測
- 初出日：2026-12-15
- リンク：https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm
- 要約：Multiverse Computingは、8 GBのJetson Orin Nano Super上でAsh-Droidを動かし、SO-101ロボットアームでペンをマグカップに入れ、さらにスナックバーを人の手のひらに渡した。どちらも卓上と手首のカメラ画像、テキスト指示だけを使い、クラウド推論や遠隔操作なしでモデルが一連の動作を行った。

  チームはMuJoCoで2つの作業をシミュレートし、つかみ損ねたときのやり直しを含む動作例をスクリプトで作った。学習素材の一部はNVIDIA Cosmosで実写に近い映像に作り直した。2つの作業そのものの実演は学習に使っていないが、事前の汎用ファインチューニングにはSO-100/101の公開コミュニティーデータを使った。今回はアーム1台と机1つでの2作業の実演であり、実機での反復試行の成功率やSO-101専用のモデル重みはまだ公開されていない。

<!-- radar-visual:ash-sim-training -->
[![上段にAsh-Droidの汎用・作業別の微調整、下段にシミュレーションデータの作成手順](<https://cdn-uploads.huggingface.co/production/uploads/68aea9113e6515ab6246bc1a/_csNR6STuTKJBgEQGMBbQ.png>)](<https://cdn-uploads.huggingface.co/production/uploads/68aea9113e6515ab6246bc1a/_csNR6STuTKJBgEQGMBbQ.png>)

*上段の橙色の工程では公開データも使う。シミュレーションだけで学ぶのは次の緑色の工程だ。下段では仮想の机でスクリプトがアームを動かし、映像の一部をCosmosで描き直している。 画像出典：[Multiverse Computing](https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:ash-sim-training -->

## 構築と運用

### MeeshoのAIコードレビュー、指摘の根拠を確認し、低リスクの変更だけを自動承認

<a id="radar-meesho-mreview-low-risk-prs"></a>

- 出典：OpenAI / Meesho
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-15
- リンク：https://openai.com/business/customer-stories/meesho-code-review-codex/
- 要約：インドのEC企業MeeshoはGPT-6.1 SolとCodex SDKで、コードレビュー用のmReviewを作った。複数のエージェントが動作、セキュリティー、性能から問題の候補を出し、別のエージェントが呼び出し元や関連サービスをたどって根拠を確かめる。コードで裏付けられない指摘はプルリクエストに投稿しない。低リスクですべてのコメントが解決済みの場合だけ自動で承認し、判断がつかない場合はリスクを高く見積もる。承認とマージは別の操作だ。

  ある変更では、価格が正しい商品に対応するかを確かめるテストなのに、すべての商品に同じ価格が入っていた。これでは順番が入れ替わってもテストは通る。mReviewがこの点を修正必須と指摘し、担当者がマージ前に価格を商品ごとに変え、対応関係を検証する処理を加えた。ベンダーが紹介した具体例であり、レビュー精度を独立に評価した結果ではない。

### 続報｜Datasette Agent、Fly Spritesで隔離したデータ整形を実演

<a id="radar-datasette-agent-fly-sprites"></a>

- 出典：Simon Willison、Fly.io
- 情報経路：ブログ
- エビデンス区分：著者の説明
- 初出日：2026-12-15
- リンク：https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/
- 要約：Simon Willisonは新しいプラグイン `datasette-agent-sandbox-sprites` を実演した。Datasette Agentが隔離環境でコードを実行し、SQLだけでは扱えないデータの取り込みや整形を行える。Fly Spritesは、Willisonが構想する汎用サンドボックスの最初の実行基盤だ。今回示されたのはプラグインのデモで、大規模な本番運用や隔離の有効性を検証した結果ではない。

  同日、[Fly.ioはSprites 2.0の一般提供を発表した](https://fly.io/blog/sprites-2/)。チェックポイントから独立した環境を複製したり、使い捨ての作業に一時ディスクを割り当てたりできる。Willisonは、Fly.ioから過去に支援を受けたが、この動画への報酬は受け取っていないと明記した。

## 深掘り

### Diaの分割画面はメモに便利、では任せられるAIアシスタントに必要なのは？

<a id="radar-dia-every-prelaunch-review"></a>

- テーマ：プロダクトと実際の導入
- 出典：Every
- 情報経路：ブログ
- エビデンス区分：著者の実測
- 初出日：2026-12-15
- リンク：https://every.to/vibe-check/vibe-check-dia-update
- 要約：Everyのチームは、刷新されたDiaを正式公開前に4日間試した。Laura Entisは同僚のプレゼン資料を見ながら分割画面でメモを取り、あとからAIに指定のテンプレートでSlack向けの感想をまとめてもらった。資料を別のチャットに貼り直す必要はなかった。一方、別の編集者が使っていないタブを片付ける定期タスクを試すと、執筆中の原稿まで非アクティブ扱いになった。いま開いている資料をそのまま使えることと、何を残すべきかをエージェントが理解できることは別だ。

  このレビューは、分割画面やメモで目の前の仕事が進めやすくなるか、過去の会話を覚えたり裏で作業を続けたりする機能を長期的に信頼できるかを分けて考える材料になる。試用期間は短く、複数のエージェントを並行して使い慣れたEveryのチームは、Diaが想定する初心者層とも異なる。The Browser Companyは先行利用を提供し、EveryのCEOは同社がAtlassianに買収される前に少額のエンジェル出資をしている。

<!-- radar-visual:dia-notes-split -->
[![Diaに講座のページ、フィードバックのメモ、Slackの操作履歴を含むチャットが横に並ぶ](<https://cdn.every.to/uploads/editor/post/4697/optimized_a95bf0dd-6adf-4e2e-b2fd-d810f4269dd7.jpg>)](<https://cdn.every.to/uploads/editor/post/4697/optimized_a95bf0dd-6adf-4e2e-b2fd-d810f4269dd7.jpg>)

*左の教材を見ながら中央にメモを取り、右のチャットでSlackに送る箇所を指定する。中央のメモが画面に残るので、送信前に原文と照らし合わせられる。 画像出典：[Every](https://every.to/vibe-check/vibe-check-dia-update)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:dia-notes-split -->
