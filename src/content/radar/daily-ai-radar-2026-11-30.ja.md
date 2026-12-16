---
title: "AIレーダー日報：2026-11-30"
date: 2026-11-30
category: radar
cadence: daily
radarFormat: 2
lang: ja
draft: false
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-30.ja-infographic.webp
---

対象期間：2026-11-29 12:00から2026-11-30 12:00まで（日本時間、開始を含まず終了を含む）。MeMoの紹介記事は今回の公開ですが、元論文は2026年5月です。

## 今日の重要な変化

- [買い物を任せても、商品と総額を承認するのは誰か](#radar-agentcore-payment-consent)
- [Rocketの年末終了に備え、コードのほかに何を持ち出すか](#radar-rocket-planned-closure)
- [SageMakerで新旧モデルを同じ条件で比べ、本番でも品質を追う](#radar-sagemaker-model-criteria)

## プロダクトと実際の導入

### AI開発サービスRocket、年末に終了予定。コードとデータの事前保存を呼びかけ

<a id="radar-rocket-planned-closure"></a>

- 出典：TechCrunch / Jagmeet Singh
- 情報経路：報道
- エビデンス区分：取材調査
- 初出日：2026-11-29
- リンク：https://techcrunch.com/2026/11/29/rocket-an-indian-rival-to-lovable-and-replit-is-shutting-down/
- 要約：TechCrunchが11月29日に報じたところによると、インドのAI開発サービスRocketは新規購入の受け付けを止め、12月31日の終了予定を利用者に通知した。その前にコードとデータをダウンロードするよう求めている。アプリを同社に預けているチームは、コードだけでなくデータを取り出せるか、別環境で再び動かせるかも確認したい。広報担当者は予定した資金調達が実現しなかったと説明した。財務数値を巡る報道には同社が異議を唱えており、終了の原因と断定できない。報道時点ではサービスがすでに止まったわけでもない。

### AgentCoreで会話中に決済可能に。課金のたびに商品と総額の承認が必要

<a id="radar-agentcore-payment-consent"></a>

- 出典：Amazon Web Services
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-29
- リンク：https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-payments-agentic-e-commerce/
- 要約：AWSは小売店が自社の買い物アシスタントにStripe、PayPal、Amazon Payを組み込めるようにした。購入者は会話を離れずに済むが、課金ごとに商品と総額を承認する。AgentCoreはエージェントが変更できない署名付きの記録を残す。入力画面は決済事業者が提供し、カードやウォレットの情報はアシスタントに渡らない。店舗は利用上限を設定でき、引き続き販売主体として不正利用や紛争に対応する。初回の対象は米国のバージニア北部、オハイオ、オレゴン、欧州のアイルランド、パリで、東京は含まれない。

### QuickからKiroへ作業を引き継ぎ。利用枠は同一アカウント・リージョン内で共有

<a id="radar-quick-kiro-brief"></a>

- 出典：Amazon Web Services
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-30
- リンク：https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-kiro-integration-shared-license/
- 要約：AWSはQuickとKiroの連携プレビューを発表した。業務担当者がQuickのデスクトップアプリで帳票の不足を調べ、その結果を作業指示にまとめ、同じ端末のKiroに引き継げる。設定済みの権限を超える操作には引き続き承認が要る。共有ライセンスでは月額20ドルのKiroの1席につき、同じAWSアカウント・リージョンの共通枠に毎月500クレジットが加わり、管理者が利用上限を設定する。IAM Identity Centerを使うQuickの新規顧客と、Kiroの枠をすでに共有している顧客が対象で、予定地域はバージニア北部とフランクフルト。管理者による試用申請が必要だ。

## 能力とエビデンス

### SageMaker AI optimizer、現行モデルも比較に含めて本番の品質を継続確認

<a id="radar-sagemaker-model-criteria"></a>

- 出典：Amazon Web Services
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-29
- リンク：https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-ai-optimizer-agent-guided/
- 要約：モデルを乗り換える前に、今のモデルにも候補と同じ問題を解かせる。AWSのSageMaker AI optimizerは業務要件から品質、応答時間、費用の評価基準をまとめ、候補を順位付けする。どれも基準に届かなければ、指示の調整や追加学習などの手段と費用の比較を示し、利用者が選んだ方法を実行する。導入後は実際のリクエストを抜き取り、品質が落ちたら知らせる。導入前後の基準をそろえられる一方、まれでも重要な仕事が評価例から漏れていれば、順位表だけでは気付けない。まずはバージニア北部とオレゴンで利用できる。

## 構築と運用

### Bedrock Guardrailsが限定プレビュー。前の会話も使ってツール呼び出しを判断

<a id="radar-bedrock-session-review"></a>

- 出典：Amazon Web Services
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-29
- リンク：https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/
- 要約：コードレビューで「自動生成ファイルは無視して」という指示は自然だが、「無視して」の一言だけでは誤判定しかねない。新しい状態付きの検査では、アプリがシステム指示と過去の会話を渡し、Bedrockが今回の依頼に関係する文脈を選ぶ。ツール実行前には会話上の制約に沿うかも確認でき、結果を受けたアプリは自らの方針で中止、利用者への確認、記録のみのいずれかを選べる。履歴の提供と結果の処理はアプリ側の仕事だ。対象はバージニア北部とオレゴンで参加を認められた顧客に限る。

### OpenClawの知識検索は既存の索引を優先。直前の更新は次の検索に回ることも

<a id="radar-openclaw-index-freshness"></a>

- 出典：OpenClaw
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-11-29
- リンク：https://github.com/openclaw/openclaw/releases/tag/v2026.11.12
- 要約：大量の資料を取り込む際、索引が完成するまで検索を待たせると時間切れになりかねない。OpenClaw 2026.11.12はmemory-wikiの検索で、今ある索引から先に回答し、裏で資料の同期を続けるようにした。変更は更新が終わった後の次の検索に現れる。ファイルを直した直後に古い回答が返っても、取り込みに失敗したとは限らない。単発のコマンドライン実行とwiki_getは引き続き同期を待つ。最新の規約や改訂したばかりの手順書を確認するなら、どの読み出し方を使うかで差が出る。

### MeMo解説：文書間の関係を独立メモリモデルに学習し、主LLMは凍結

<a id="radar-memo-tutorial"></a>

- 出典：Daily Dose of Data Science / Avi Chawla
- 情報経路：Newsletter、ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-29
- リンク：https://blog.dailydoseofds.com/p/rag-vs-memo-rag-clearly-explained
- 要約：11月29日の新しい解説はMeMoを紹介しますが、元論文は2026年5月14日にv1、20日にv2が提出されたもので、当日の新モデル発表ではありません。まずLLMが文書群から、複数文書の手掛かりを結ぶものを含む問答を作り、別の小型メモリモデルを微調整します。問い合わせ時には主LLMを凍結したまま質問を分け、記憶モデルからテキストの短い回答を受け取って統合します。論文によれば主LLMの重みやlogitsへのアクセスが不要で、閉鎖型モデルとも接続できます。一方、学習と知識更新には計算費用がかかります。解説は安定し関係の密な知識を記憶モデルへ、新しい情報を検索へ振り分ける使い方を提案します。検索コストが語料規模に依存しないという主張は推論段階に限られ、総学習・保守費が一定、回答が常に正しいという意味ではありません。

<!-- radar-visual:memo-training-query -->
[![文書の問答化、記憶モデルの学習、凍結した主モデルの問い合わせを三列で示すMeMoの解説図](<https://substack-post-media.s3.amazonaws.com/public/images/1362ff7b-712a-48fe-90f5-4b1757e0044f_1280x720.jpeg>)](<https://substack-post-media.s3.amazonaws.com/public/images/1362ff7b-712a-48fe-90f5-4b1757e0044f_1280x720.jpeg>)

*左で文書間の関係を含む問答を作り、中央で別の記憶モデルを微調整します。右では凍結した主モデルが問いを分け、記憶モデルへの問い合わせと短い返答から回答を組み立てます。「文書を見ない」は記憶モデルのこの学習入力を指し、無料の学習や常に正しい知識、計算不要の検索を意味しません。 画像出典：[Daily Dose of Data Science / Avi Chawla](https://blog.dailydoseofds.com/p/rag-vs-memo-rag-clearly-explained)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:memo-training-query -->

### Willison：手でコードを書く比重が下がっても、工学的判断は残る

<a id="radar-simon-engineering-judgment"></a>

- 出典：Simon Willison’s Weblog
- 情報経路：ブログ
- エビデンス区分：見解・推論
- 初出日：2026-11-29
- リンク：https://simonwillison.net/2026/Nov/29/lennys-podcast/
- 要約：Simon Willisonは11月29日のブログで、11月16日に収録された対談を振り返りました。そこで抜き出した論点は「ソフトウェア工学が解決済み」ではありません。コーディングAgentで手入力の比重が下がっても、何を作るべきか、何が可能か、どの取捨選択をするかを判断し、性能と安全性を担保する責任は残るというものです。本人は長年の工学的知識があるからこそAgentの成果を素早く見極められると述べ、個人用の試作品と他人が使う製品も区別します。開発者自身の仕事の変化に関する見解であり、全職種の代替や非技術者の創作能力を示す統計ではありません。チームへの示唆は、コードの生成量だけでなく、目標の定義、リスクの確認、結果への責任を誰が担うかを考えることです。

## 産業とガバナンス

### 継続追跡 · AIの仕事をどう評価するか：資格の最低線とは別に、有償の試作を見る

<a id="radar-luke-assessment"></a>

- 出典：老范讲故事 / Luke Fan
- 情報経路：ブログ
- エビデンス区分：見解・推論
- 初出日：2026-11-30
- リンク：https://lukefan.com/2026/11/30/meritocracy-ai-exams/
- 要約：Luke Fanは11月27日のAIと雇用の議論を引き継ぎ、11月30日は評価と長期的な順位付けに焦点を移しました。資格試験で最低要件を確かめることと、限られた席を争う順位試験が実務能力を予測することは別だと論じます。変化が速く試験問題も定まらないAI関連の仕事では、新人に報酬のある実案件を試してもらい、指導者にも時間を確保し、顧客の反応から改善する方法を提案します。同時に転職訓練中の生活支援を求め、「誰でもAIを率いて起業できる」という成功論には反対します。これは評価と移行支援に関する見解で、雇用総数や試用の効果を測った実験ではなく、安全性が重要な職種の厳格な訓練を否定するものでもありません。実施には機会、報酬、失敗費用の分担も検討が必要です。

<!-- radar-visual:assessment-exam-trial -->
[![試験の階段とAI試作品の提示を対比し、二つの評価経路を表す著者のイラスト](<https://pictures.lukefan.com/meritocracy-ai-exams/meritocracy-ai-exams-01.jpg>)](<https://pictures.lukefan.com/meritocracy-ai-exams/meritocracy-ai-exams-01.jpg>)

*左は試験と順位で既存の席を目指す経路、右は試作品を顧客に見せて反応を聞く経路です。著者の評価方法に関する比較であり、採用実験や実際の成約画面、安全上の資格を不要とする証拠ではありません。 画像出典：[老范讲故事 / Luke Fan](https://lukefan.com/2026/11/30/meritocracy-ai-exams/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:assessment-exam-trial -->
