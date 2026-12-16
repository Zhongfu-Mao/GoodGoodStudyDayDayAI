---
title: "AIレーダー日報：2026-11-22"
date: 2026-11-22
category: radar
cadence: daily
radarFormat: 2
lang: ja
draft: false
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-22.ja-infographic.webp
---

対象期間：2026年11月21日12:00から11月22日12:00まで（日本時間）。

## 今日の重要な変化

- [AI短編の肖像利用、最初の個別契約と一般募集の違い](#radar-shortical-actor-consent)
- [同じ重みでも周回数が変わる。層数だけでは見えない計算量](#radar-transformers-loop-support)
- [Knowledge factory：実行担当が不足を報告し、専任の管理者が知識を更新する](#radar-knowledge-factory)

## プロダクトと実際の導入

### 俳優の分身が出演するAI短編ドラマ、Shorticalの第1作は個別契約

<a id="radar-shortical-actor-consent"></a>

- 出典：TechCrunch / Lucas Ropek
- 情報経路：報道
- エビデンス区分：取材調査
- 初出日：2026-11-21
- リンク：https://techcrunch.com/2026/11/21/is-selling-an-ai-version-of-your-face-to-this-microdrama-startup-the-future-of-hollywood/
- 要約：短編ドラマ「Inevitable」では、俳優のアキ・アヴニが自分の肖像を制作会社に貸す本人役を演じる。画面に映るのは本人のデジタル分身だ。11月21日にTechCrunchが掲載した本人と制作側への取材によると、ShorticalがAI作品に実在の人物の肖像を使ったのは初めてで、本人と個別に契約した。同社はウェブサイトでも肖像を提供する人を募っているが、この窓口での成約は取材時点でゼロだった。他の出演希望者が同じ形で参加できるか、どんな報酬を得られるかは今後の契約次第だ。

## 能力とエビデンス

### Transformers 5.24.0が反復型モデルに対応。周回数を変えられるかは重み次第

<a id="radar-transformers-loop-support"></a>

- 出典：Hugging Face / Transformers
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-11-21
- リンク：https://github.com/huggingface/transformers/releases/tag/v5.24.0
- 要約：層数を数えるだけでは、推論時の計算量を小さく見積もりかねない。Transformersが新たにサポートしたInkling 2 Miniのデコーダーは24層だが、第6層から第17層は3回通る。周回数を変えられる研究用の重みも別にある。NVIDIAのDoryは同じ重みのまま、推論時に周回数を変えて速度と品質の兼ね合いを探れる。応答時間を比較するなら、使った重みと周回数を併記したい。今回の日付はライブラリへの対応追加で、各モデルの初公開日ではない。

### 継続追跡：二つのリーマン予想候補証明、主張と検証を分ける

<a id="radar-riemann-proof-claims"></a>

- 出典：Latent.Space / AINews
- 情報経路：Newsletter
- エビデンス区分：見解・推論
- 初出日：2026-11-21
- リンク：https://latent.space/p/ainews-riemann-hypothesis-proved-twice-independently/
- 要約：AINewsは、Levent Alpögeが主張するClaudeとの共同論証と、Alessandro Masulloによる人間の候補草稿を並べて論じた。前者はLean資料、後者は長年の手作業を重視する。記事自体も使用モデル、人間の誘導、検証進捗などの未確定事項を挙げており、見出しの「proved」を数学界の承認と受け取ることはできない。先の人間の草稿公告からの追加論点は、AI協働の論証をどう検査し、長大な形式資料を自然言語の命題にどう対応させるかだ。コード公開、コンパイル完了、命題と公理の範囲の確認は異なる段階であり、候補の主張は引き続き独立検証を要する。

## 構築と運用

### FastMCP 4.2.4、認可状態を修正。個別の変換エラーでも他のツールは一覧に残る

<a id="radar-fastmcp-proxy-and-listing"></a>

- 出典：PrefectHQ / FastMCP
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-11-21
- リンク：https://github.com/PrefectHQ/fastmcp/releases/tag/v4.2.4
- 要約：一つのツールに定義の変換を適用できないだけで、ほかのツールまで見えなくなる問題をFastMCPが修正した。変換に失敗したものだけを非表示にし、残りは一覧に出せる。OAuthプロキシでは、同時リクエストで認可情報を重複して引き換えられた問題を直し、取り消したアクセストークンは更新後も無効なままにした。ツールが利用できることと、取り消した権限が戻らないことは、更新時に別々に確かめたい。

### Knowledge factory：実行agentが不足を報告し、curatorが知識を保守

<a id="radar-knowledge-factory"></a>

- 出典：LangChain / Harrison Chase
- 情報経路：公式、ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-21
- リンク：https://www.langchain.com/blog/knowledge-factory
- 要約：LangChainは組織の知識を、作業手順、比較的安定した業務知識、最新データへのアクセス方法に分ける。全データを膨張し続ける記憶に複製するのではない。実行agentが不足や誤りを報告し、別のcurator agentが報告、実行trace、原資料を照合して定期的に更新する。売上報告の例では、DB列名の変更と人間からの書式変更を、それぞれ関連skillへ戻す。「問題の発見」と「知識の保守」を分離し、目先の仕事を終えるために共有事実を書き換えることを避ける設計だ。LangChainの社内実践の説明であり、全組織に有効と実証された標準ではない。

### Muru：リクエスト内部のSQLと外部呼び出しを可視化

<a id="radar-muru-tracing"></a>

- 出典：Simon Willison / Graham Dumpleton
- 情報経路：ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-21
- リンク：https://simonwillison.net/2026/Nov/21/muru/
- 要約：Simon Willisonは、mod_wsgi作者がAIを使って開発するRustサーバーMuruと、その継続的な開発記録を紹介した。最新記事はFlaskの書店を例に、wraptureの計装と開発toolbarでSQL、外部通信、例外を追う。「書籍一覧を取得した後、各冊の著者と在庫を個別に問い合わせる」N+1を見つけ、JOINと在庫の一括取得へ直すと、例ではSQL一回と外部呼び出し一回になる。toolbarは開発実行用で、本番でもページに挿入されるという意味ではない。追跡にはPython 3.12と対応依存が必要で負荷も増える。AIに関する要点は専門家の判断を伴う開発支援であり、新しいagentモデルの公開ではない。

[追跡toolbarの詳細：Graham Dumpleton原文](https://grahamdumpleton.me/posts/2026/11/muru-tracing-in-the-toolbar/)

<!-- radar-visual:muru-request-trace -->
[![Muruのrequest traceで書籍一覧の後に著者クエリと外部在庫呼び出しが交互に並ぶ](<https://grahamdumpleton.me/posts/2026/11/muru-tracing-in-the-toolbar/trace.png>)](<https://grahamdumpleton.me/posts/2026/11/muru-tracing-in-the-toolbar/trace.png>)

*字下げに注目すると、booksの下で著者クエリと在庫呼び出しが繰り返され、右の時間帯は同じrequest内での順序を示す。これは著者の書店例の修正前の画面であり、修正後の一回のクエリや一般的な性能指標ではない。 画像出典：[Graham Dumpleton](https://simonwillison.net/2026/Nov/21/muru/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:muru-request-trace -->

### ByteByteGo：バージョン、配置、運用責任で公開重みとAPIを比較

<a id="radar-open-weights-tradeoffs"></a>

- 出典：ByteByteGo
- 情報経路：Newsletter
- エビデンス区分：見解・推論
- 初出日：2026-11-21
- リンク：https://blog.bytebytego.com/p/ep234-docker-vs-kubernetes
- 要約：今号のシステム設計newsletterには、公開重みとホスト型モデルの七つのトレードオフを示すAI向け図解がある。モデルファイルを持てば版の固定、重みの検査、配置を自分で選べる一方、実行環境と運用も引き受ける。ホスト型APIではsnapshotの廃止、接続形態、利用規約を確認する必要がある。費用も一回の呼び出し単価だけでなく稼働率と運用負担で変わる。これは選定時の質問集であり、全ベンダー共通の仕様表ではない。微調整、商用ライセンス、private配置の可否は個別モデルとサービスごとの確認が必要だ。

## 産業とガバナンス

### 計算資源の供給網：融資、調達、長期契約の連鎖リスク

<a id="radar-compute-contract-chain"></a>

- 出典：老范讲故事
- 情報経路：ブログ
- エビデンス区分：見解・推論
- 初出日：2026-11-22
- リンク：https://lukefan.com/2026/11/22/us-china-chip-decoupling-taco-tech-selloff/
- 要約：この産業評論は計算資源ビジネスを、許可、GPU調達、銀行融資、施設建設、長期契約に分解する。一箇所の停滞が納入やcash flowに波及し、取引の回復も単なる価格変更では済まない、という見方だ。「施設が完成したこと」と「安定し履行可能な顧客契約があること」を区別する。企業事例と政策判断は著者が引用する報道に基づくため、全顧客に同じ制限があるとの一般化や、今後の株価の確定予測には使えない。価値は契約と融資の依存関係を考える点にあり、評論を法令原文として扱うべきではない。
