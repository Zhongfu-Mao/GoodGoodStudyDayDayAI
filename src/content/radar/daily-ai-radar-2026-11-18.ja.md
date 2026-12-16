---
title: "AIレーダー日報：2026-11-18"
date: 2026-11-18
category: radar
cadence: daily
radarFormat: 2
lang: ja
draft: false
tags: []
description: "NVIDIAのデータセンター売上高、Microsoftの重みのライセンス、GPT‑6.2の役割分担。"
coverImage: /images/radar/daily-ai-radar-2026-11-18.ja-infographic.webp
---

補遺｜対象期間は日本時間の2026年11月17日12時から18日12時まで。深掘りは当日の新規ニュースと区別した。

## 今日の重要な変化

- [NVIDIAのデータセンター売上高は前年同期比110％増。次期は1週長い](#radar-nvidia-fy27-q3)
- [Microsoftがモデルの重みを顧客のAzure環境で運用する選択肢を提示](#radar-mai-licensed-weights)
- [GPT‑6.2の2モデルは複雑な作業と日常業務を分担](#radar-gpt62-astra-sol)

## 産業とガバナンス

### NVIDIAの四半期売上高は1,158億ドル、データセンターが約93％

<a id="radar-nvidia-fy27-q3"></a>

- 出典：NVIDIA
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-17
- リンク：https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-third-quarter-fiscal-2027
- 要約：10月25日までの2027年度第3四半期に、NVIDIAの売上高は前年同期比103％増えた。うちデータセンター部門は1,076億ドルで110％増。次の四半期は通常より1週長く、会社予想の売上高は1,300億ドルを中心に上下3％の範囲だ。中国向けデータセンター用コンピューティングの売上高は想定していない。この見通しを納品済みの実績と取り違えてはいけない。

[米証券取引委員会への届出と決算資料](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000088/0001045810-26-000088-index.htm)

### Isomorphic Labs、シリーズCで50億ドルを調達

<a id="radar-isomorphic-series-c"></a>

- 出典：Isomorphic Labs
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-17
- リンク：https://www.isomorphiclabs.com/articles/isomorphic-labs-announces-series-c-investment-round
- 要約：Isomorphic LabsはGreenoaksとセコイア・キャピタルが共同で主導するシリーズCで50億ドルを調達した。Alphabetも引き続き出資した。資金はAI創薬基盤の拡充と候補薬の開発に充てる方針だ。今回分かるのは研究開発に投じられる資金の規模である。製品の売上高や候補薬の臨床上の有効性を示す数字ではない。

## プロダクトと実際の導入

### Microsoft、モデルの重みをライセンス提供。顧客のAzure環境で運用可能に

<a id="radar-mai-licensed-weights"></a>

- 出典：Microsoft AI
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-17
- リンク：https://microsoft.ai/news/microsoft-ignite-2026/
- 要約：MicrosoftはIgniteで七つのMAIモデルと「MAI Licensed Weights」を紹介した。契約した企業は自社データで対象モデルを調整し、自社のAzure環境に置いてアクセスを管理できるという。ホスト型APIを呼び出す方式に加え、企業自身が配置や調整を担う選択肢ができる。商用ライセンスの発表であり、誰でも重みを入手できるわけでも、どのクラウドでも使えるという意味でもない。

### Suno、楽曲から短い映像を生成。映像用クレジットは別枠

<a id="radar-suno-visuals"></a>

- 出典：Suno
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-17
- リンク：https://suno.com/blog/introducing-visuals
- 要約：Sunoはウェブ、iOS、Android向けにVisualsを公開した。ライブラリの曲から最初に最長15秒のクリップを作り、延長や編集、テキストでの再指示ができる。曲の構成や歌詞に合わせて映像を作るというのが同社の説明で、実際の同期精度は作品ごとに確認が必要だ。楽曲用と映像用のクレジットは別売りで、既に持つ楽曲用の残高をそのまま映像制作には使えない。

### Gemini のタスク代行：実行環境と操作権限を分けて見る

<a id="radar-gemini-tasks-authorization"></a>

- 出典：Google
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-17
- リンク：https://blog.google/innovation-and-ai/products/gemini-app/tasks-in-gemini-free-new-features/
- 要約：Google は Gemini 4 Hydrogen を使う無料アップデートを米国、日本、韓国、カナダ、オーストラリア、インドで順次提供し、より高度な機能は米国から始めると発表した。公式説明ではタスクを独立した仮想マシンで実行するが、一部の操作には確認や事前承認が必要。仮想マシンは実行環境を隔離するもので、アプリへの権限付与やタスクの成功を保証するものではない。

<!-- radar-visual:gemini-channels -->
[![Gemini の設定で Channels を選ぶ画面とテキスト、メールの選択肢](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/resized_Gemini_Tasks_-_Text__Ema.width-1200.format-webp.webp>)](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/resized_Gemini_Tasks_-_Text__Ema.width-1200.format-webp.webp>)

*左で Channels を選ぶと、右にタスクを開始して進捗を受け取る連絡手段が表示される。どこから依頼できるかと、どの操作まで任せるかは別の設定だ。 画像出典：[Google](https://blog.google/innovation-and-ai/products/gemini-app/tasks-in-gemini-free-new-features/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:gemini-channels -->

### ChatGPT for Sales：商談準備やフォローに顧客情報を活用

<a id="radar-chatgpt-sales-plugins"></a>

- 出典：OpenAI
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-17
- リンク：https://openai.com/index/introducing-chatgpt-for-sales/
- 要約：OpenAI は Sales プラグインと、30 超の新規または強化されたパートナープラグインを発表した。CRM や通話などの情報を、商談準備、提案、フォローに使う。利用範囲はプラン、地域、管理者設定、アカウントの認可に左右される。元のシステムに結果を書き戻せるかは、各プラグインと確認手順による。発表は業務ツールとの接続を示すもので、成約率の改善を実証したものではない。

<!-- radar-visual:sales-workflows -->
[![ChatGPT for Sales が営業の業務別に示す6群のツール](<https://images.ctfassets.net/kftzwdyauwt9/48BvXASnmKpi0EzXrUaWyG/5dc54e82256fe60ad4fe6431d3a6412e/introducing-chatgpt-for-sales-connected-tools.png>)](<https://images.ctfassets.net/kftzwdyauwt9/48BvXASnmKpi0EzXrUaWyG/5dc54e82256fe60ad4fe6431d3a6412e/introducing-chatgpt-for-sales-connected-tools.png>)

*左下は商談の記録、上段中央は顧客管理、右下は見積もりや契約だ。一社のフォローでも三つの領域をまたぐが、掲載されているだけで各システムの更新権限があるわけではない。 画像出典：[OpenAI](https://openai.com/index/introducing-chatgpt-for-sales/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:sales-workflows -->

## 能力とエビデンス

### GPT‑6.2：複雑な仕事向けの Astra、日常業務向けの Sol

<a id="radar-gpt62-astra-sol"></a>

- 出典：OpenAI
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-17
- リンク：https://openai.com/index/introducing-gpt-6-2-astra-sol/
- 要約：OpenAI は複雑で複数の工程にまたがる仕事に Astra、日常的なタスクに Sol を位置付ける。発表で明示された提供先は開発者向け API と、ChatGPT Work・Codex の Plus、Pro、Enterprise、Edu ユーザー。同社によると、一部の評価では新モデルが少ない出力トークンでタスクを完了した。ワークフロー全体のコストを比べるには、入力、キャッシュ、ツールとの往復、再試行も見る必要がある。

## 構築と運用

### Datasette Lite：ブラウザーで Python を動かし、デモのバージョンを固定

<a id="radar-datasette-lite-workers"></a>

- 出典：Simon Willison
- 情報経路：ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-17
- リンク：https://simonwillison.net/2026/Nov/17/datasette-lite/
- 要約：新しい Datasette Lite では、Service Worker がリクエストを捕捉し、親ページを経由して、Pyodide と Datasette を動かす Web Worker に渡す。リンクで Datasette、SQLite、プラグインのバージョンを指定でき、再現用データの共有に別のアプリサーバーを立てる必要はない。地図プラグインの更新ではなく、ブラウザー内の実行方式の変更。外部データの読み込みには引き続き CORS の許可が必要になる。

<!-- radar-visual:datasette-worker -->
[![Datasette Lite のブラウザー内のリクエストと応答の経路](<https://static.simonwillison.net/static/2026/datasette-lite-diag.webp>)](<https://static.simonwillison.net/static/2026/datasette-lite-diag.webp>)

*実線を追うと、リクエストは Service Worker とページのスクリプトを経て右の緑の領域に届き、Python が SQLite に問い合わせる。破線はページへ応答を返す経路で、この往復はブラウザー内で完結する。 画像出典：[Simon Willison](https://simonwillison.net/2026/Nov/17/datasette-lite/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:datasette-worker -->

## 深掘り

### Cloudflare インタビュー：行動の選択と、型付き項目の抽出

<a id="radar-cloudflare-clef-clairic"></a>

- テーマ：構築と運用
- 出典：Latent.Space／Richard MacManus
- 情報経路：Newsletter
- エビデンス区分：見解・推論
- 初出日：2026-11-17
- リンク：https://latent.space/p/cloudflare/
- 要約：Cloudflare の AI プラットフォーム製品責任者は、判断を担う Clef と、入力から型付きの項目を取り出す Clairic を区別した。自由な文章生成が必要か、それとも選択肢や構造化された値だけで足りるかを考える手掛かりになる。より幅広いモデルを試し、事後学習を重視する方針にも触れたが、それらのモデルを公開したという発表ではない。

### 外部サンドボックス：コードの実行と、エージェント全体の隔離は別

<a id="radar-external-sandboxes-code"></a>

- テーマ：構築と運用
- 出典：Simon Willison／Prime Radiant
- 情報経路：ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-17
- リンク：https://blog.primeradiant.com/external-sandboxes-for-coding-agents/
- 要約：著者は三つの試作を通じて、コーディングエージェントを元の環境に残し、一部の処理を外部の実行環境に渡す構成を示した。境界はサンドボックスを実際に通るツールで決まる。たとえば編集がホスト側で行われるなら、外部サンドボックスの制約は及ばない。初出は対象期間より前で、期間内の著者の追加紹介を機に取り上げた。三つの試作は包括的な安全性評価ではない。

### 推論チップ解説：単一リクエストのデコードでメモリ往復を見る理由

<a id="radar-rdu-decode-dataflow"></a>

- テーマ：構築と運用
- 出典：Daily Dose of Data Science
- 情報経路：Newsletter
- エビデンス区分：著者の説明
- 初出日：2026-11-17
- リンク：https://blog.dailydoseofds.com/p/the-next-ai-inference-architecture
- 要約：SambaNova の協力を明記し、同社の RDU を例にした解説。GPU のデコードでは一部の演算の間で中間結果がメインの GPU メモリを経由するのに対し、データフロー型チップは一部の中間結果をチップ内のパイプラインに残す。注目点は見出しの倍率ではなく、中間データの受け渡し先。本文の数値はハードウェアやモデルの条件が異なり、同一条件での GPU 比較とは読めない。
