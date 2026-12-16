---
title: "AIレーダー日報：2026-11-20"
date: 2026-11-20
category: radar
cadence: daily
radarFormat: 2
lang: ja
draft: false
tags: []
description: "Anthropicの取引開始、AWSでのエージェントによる従量購入、LegalBrainのCopilot対応。"
coverImage: /images/radar/daily-ai-radar-2026-11-20.ja-infographic.webp
---

補遺｜対象期間は日本時間の2026年11月19日12時から20日12時まで。深掘りは当日の新規ニュースと区別した。

## 今日の重要な変化

- [Anthropicの初値は111.50ドル。会社の調達額は初値で再計算しない](#radar-nasdaq-ant-first-trade)
- [AWSでエージェントが都度購入。顧客が販売者や予算を指定](#radar-marketplace-agent-payments)
- [日本の法務担当者がCopilot内でLegalBrainの出典を確認可能に](#radar-legalbrain-copilot)

## 産業とガバナンス

### Anthropicが取引開始。初値111.50ドルと公開価格83ドルの違い

<a id="radar-nasdaq-ant-first-trade"></a>

- 出典：Nasdaq
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-19
- リンク：https://www.nasdaq.com/newsroom/anthropic-marks-ipo-at-nasdaq
- 要約：ナスダックは11月19日、Anthropic株の取引が銘柄コードANTで始まり、初値が111.50ドルとなったと発表した。初値は公開市場で最初に売買が成立した価格だ。前日に決まった公開価格は83ドルで、差額が発行会社に追加で入るわけではない。実際に何株を受け渡し、引受会社が追加購入したかは、取引開始とは別に決済の開示で確認する。

## プロダクトと実際の導入

### AWS Marketplace、対象APIをエージェントが利用ごとに購入可能に

<a id="radar-marketplace-agent-payments"></a>

- 出典：AWS
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-19
- リンク：https://aws.amazon.com/about-aws/whats-new/2026/11/marketplace-agentic-payments-agentcore/
- 要約：調査エージェントが有料検索を一度だけ使いたい場合、AgentCore payments経由で対象のAWS Marketplace商品をリクエスト単位で購入できる。代金は米ドルで既存のAWS請求にまとまる。利用者は支出上限や許可する販売者を決められ、プライベートマーケットプレイスのポリシーも残る。対象商品と対応リージョンが限られ、包括的な購入権限を与える仕組みではない。

### Amazon Connect、返金業務の例外や承認条件を作業計画に反映

<a id="radar-connect-approval-rules"></a>

- 出典：AWS
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-19
- リンク：https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-connect-resolutions/
- 要約：AWSはAmazon ConnectのResolutionsを一般提供した。管理者が手順書や業務の説明を渡すと、システムが不足点を質問し、人の判断が必要な例外や承認の条件を作業計画に反映する。例えばカード取引の異議申し立てでは、履歴照会、領収書の取り寄せ、処理の承認は別の段階だ。書類がそろっても承認済みとは限らない。銀行の例は利用イメージで、顧客の平均処理時間の実測値ではない。

### LegalBrainがCopilotに対応、日本法の調査結果から出典をたどれるように

<a id="radar-legalbrain-copilot"></a>

- 出典：弁護士ドットコム
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-19
- リンク：https://prtimes.jp/main/html/rd/p/000000614.000044347.html
- 要約：弁護士ドットコムは「LegalBrain エージェント」をMicrosoft Copilotに対応させた。企業法務や法律事務所はCopilot上で日本の法令、判例、ガイドラインを検索し、回答から根拠となる箇所を確認できる。9月のClaude向けコネクタに続き、MCPを使って利用窓口を増やした。組織がCopilotを導入済みでも、有効なLegalBrain契約と管理者の許可が必要だ。

<!-- radar-visual:legalbrain-sources -->
[![LegalBrain Agent の回答中の参照番号と右側の参考文献欄](<https://prcdn.freetls.fastly.net/release_image/44347/614/44347-614-92a4fc6047b911a6675b2300ed9c342b-2048x1152.png>)](<https://prcdn.freetls.fastly.net/release_image/44347/614/44347-614-92a4fc6047b911a6675b2300ed9c342b-2048x1152.png>)

*回答に付いた青い番号を手がかりに、右の参考文献を照合できる。図は LegalBrain Agent 自体の画面で、Copilot の操作画面ではない。 画像出典：[弁護士ドットコム](https://prtimes.jp/main/html/rd/p/000000614.000044347.html)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:legalbrain-sources -->

## 構築と運用

### Gemini のツール検索：名前と説明を残し、引数定義は必要時に読み込む

<a id="radar-gemini-tool-retrieval"></a>

- 出典：Google
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-19
- リンク：https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/
- 要約：Gemini Interactions API で Tool Retrieval のプレビューが始まった。遅延読み込み対象のツールも名前と説明は提示し、必要になった時点で完全な引数定義を取得する。クライアント側で検索を管理する方式は往復が一回増える。検索自体の固定入力分に加え、読み込んだ定義も入力として課金される。削減効果は読み込まずに済む定義と追加負荷の比較で測るもので、ツール数だけでは判断できない。

### LangSmith Tool Gateway：呼び出しに ID、認証情報、ポリシー、追跡を接続

<a id="radar-langsmith-tool-gateway"></a>

- 出典：LangChain
- 情報経路：ブログ
- エビデンス区分：公式発表
- 初出日：2026-11-19
- リンク：https://www.langchain.com/blog/langsmith-tool-gateway
- 要約：Agent Platform の公開ベータとして、ツールへのアクセス、呼び出し元 ID、認証情報の管理をゲートウェイにまとめ、呼び出し結果をトレースに接続する。モデルがツールを認識しても、そのユーザーが操作を許可されたとは限らない。モデル呼び出しの予算管理は別の LLM Gateway が担う。個々のエージェントで認可を重複実装する負担は減らせるが、実際の権限と必要な承認は設定しなければならない。

<!-- radar-visual:tool-gateway -->
[![LangSmith のツール呼び出しにおける認証情報の取得と記録の流れ](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6afe621e80523ccef7ddb24f_image.png>)](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6afe621e80523ccef7ddb24f_image.png>)

*上段は左から、呼び出し元の識別、トークンの付与、ポリシーの確認を経て転送する流れだ。下向きの矢印はそれぞれ認証情報の取得先と呼び出しの記録先を示す。 画像出典：[LangChain](https://www.langchain.com/blog/langsmith-tool-gateway)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:tool-gateway -->

### Performance Factory：調査からデプロイ後の確認まで、同じタスクで追う

<a id="radar-performance-factory-closure"></a>

- 出典：OpenAI
- 情報経路：公式
- エビデンス区分：著者の説明
- 初出日：2026-11-19
- リンク：https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/
- 要約：OpenAI はクラウドの性能回帰ワークフローを紹介した。アラートでタスクを作り、エージェントが原因を調べて修正を提案する。エンジニアが審査・デプロイした後、別のエージェントが同じタスクを引き継ぎ、性能の回復を確かめる。三か月の調査や原因特定の件数は内部運用の記録であり、全提案の正確さを意味しない。修正の提出だけでは完了にせず、運用指標で閉じる構成が要点だ。

<!-- radar-visual:worker-regression -->
[![ワーカーの起動時間が延びた事例とロールバック前後の推移](<https://images.ctfassets.net/kftzwdyauwt9/5w8KpwlFR3tNfJbAStImkG/ee5f1df65a302cb09dde0a7d52d09138/performance-factory-worker-startup-report.png>)](<https://images.ctfassets.net/kftzwdyauwt9/5w8KpwlFR3tNfJbAStImkG/ee5f1df65a302cb09dde0a7d52d09138/performance-factory-worker-startup-report.png>)

*左の緑線は約20秒から45秒以上に延び、ロールバック後に黄色の基準線付近へ戻った。一方、右下の再発防止策はまだ草案で、復旧と恒久対策の完了は区別できる。 画像出典：[OpenAI](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:worker-regression -->

### エージェント製データアプリ：画面だけにアクセス制御を置かない

<a id="radar-data-app-resource-permissions"></a>

- 出典：Daily Dose of Data Science
- 情報経路：Newsletter
- エビデンス区分：著者の説明
- 初出日：2026-11-20
- リンク：https://blog.dailydoseofds.com/p/vibe-coding-has-a-blind-spot
- 要約：Deepnote と Retool の協力によるデモを含み、複数のエージェントが作るデータアプリで、検査可能な実行環境や権限を共有する方法を説明する。Retool の例では異なるユーザーが同じクエリを送り、リソース側の ID と行フィルターで返す内容を変える。データが画面に届く前に制御するという説明であり、小さなデモが本番環境の安全監査や規模評価を代替するわけではない。

## 深掘り

### PostgreSQL 19：指定位置までスタンバイが再生してから読む

<a id="radar-postgresql-wait-lsn"></a>

- テーマ：構築と運用
- 出典：PostgreSQL Global Development Group
- 情報経路：公式
- エビデンス区分：著者の説明
- 初出日：2026-11-19
- リンク：https://www.postgresql.org/about/news/postgresql-19-released-3449/
- 要約：PostgreSQL 19 の `WAIT FOR LSN` により、スタンバイが指定の LSN まで WAL を再生するのを待ってから後続の読み取りを行える。書き込み・永続化を待つことと、再生を待つことは異なり、モード選択とタイムアウト処理が必要。主系で書いた後にスタンバイを読むアプリで read-your-writes の経路を構成する道具であり、すべてのスタンバイ読み取りを自動的に強い整合性へ変えたり、複製遅延をなくしたりはしない。

補足資料：[WAIT のモードとタイムアウト](https://www.postgresql.org/docs/19/sql-wait.html)。

### Vercel Board：共有スレッドにエージェント間の仕事と引き継ぎを残す

<a id="radar-vercel-board-coordination"></a>

- テーマ：構築と運用
- 出典：Vercel
- 情報経路：ブログ
- エビデンス区分：公式発表
- 初出日：2026-11-18
- リンク：https://vercel.com/blog/introducing-vercel-board
- 要約：実験的な Board はタスク、取得、状態、更新、結果を共有スレッドに保持し、異なるエージェントが CLI や SDK で協働する。イベントによる処理の起動や grants によるアクセス制御も備える。調整とメッセージ保存の仕組みであり、出力が審査済みだと保証するものではない。初出は対象期間より前だが、今回の Every の議論を機に、提出と結果検証の違いを考える材料として取り上げた。

### 商品を選ばせることと、支払いを決めさせることは別

<a id="radar-shopping-agent-human-choice"></a>

- テーマ：プロダクトと実際の導入
- 出典：Every／Grant Harvey
- 情報経路：Newsletter
- エビデンス区分：見解・推論
- 初出日：2026-11-19
- リンク：https://every.to/context-window/what-we-let-our-agents-buy
- 要約：Every はチームの購買エージェント利用経験を集め、検索、比較、カートへの追加、最終的な購入判断を区別した。記事は話題の新しいウォレットをまだ試していないとも明記するため、その機能の実測ではない。商品への慣れ、失敗の損失、最初の妥当な候補を受け入れられるかで委任範囲を考える提案であり、決済が滑らかなら選択も正しいという主張ではない。

### Linear インタビュー：仕事を作るエージェントと、人の調整

<a id="radar-linear-agent-coordination"></a>

- テーマ：プロダクトと実際の導入
- 出典：Latent.Space／Cristina Cordova
- 情報経路：Newsletter、ポッドキャスト
- エビデンス区分：見解・推論
- 初出日：2026-11-19
- リンク：https://latent.space/p/linear-scaling/
- 要約：Linear の COO は、エージェントが作る作業項目の割合が増えても、人は製品に戻って調整すると説明する。サポートでも AI が下書きし、人が送信を決める。事業拡大と代理利用を同時に語るインタビューだが、前者を後者の因果効果として証明してはいない。作業項目数、売上、継続率は、エージェントの有効な成果をそのまま測る指標ではない。
