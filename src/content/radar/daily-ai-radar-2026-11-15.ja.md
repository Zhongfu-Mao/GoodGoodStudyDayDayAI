---
title: "AIレーダー日報：2026-11-15"
date: 2026-11-15
category: radar
cadence: daily
radarFormat: 2
lang: ja
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-15.ja-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-11-15.ja.mp3
audioDuration: 843
audioSize: 6741190
audioNotice: "表紙とAI音声は初版（6件）のものです。本文は4件を追加し、全10件に更新しました。"
draft: false
plainSummary: "Cybercabの月額料金をめぐる発言と正式な契約条件を区別する。把持シミュレーションの時間刻み、ブラウザ操作のつまずき、文書の参照先も確認する。"
---

対象期間：2026-11-14 12:00 から 2026-11-15 12:00（日本時間、開始時刻を含まず終了時刻を含む）。

## 今日の重要な変化

- [マスク氏が挙げた月額約115ドルは目安、料金改定の発表ではない](#radar-cybercab-fee-response)
- [Motphysの把持テスト、時間刻みを変えても合格率100%とは](#radar-motrixsim-step-size)
- [Browser Useが成功過程の障害を記録、実行13回と判定39件を区別](#radar-browser-use-gotchas)

## プロダクトと実際の導入

### マスク氏、Cybercabの月額料金は高すぎると回答、約115ドルは比較の目安

<a id="radar-cybercab-fee-response"></a>

- 出典：Elon Musk / Tesla
- 情報経路：X
- エビデンス区分：著者の説明
- 初出日：2026-11-14
- リンク：https://x.com/elonmusk/status/2121492849002987844
- 要約：Teslaはすでに一部の顧客に個人向けCybercabの予約を案内していた。[招待を受けたマルケス・ブラウンリー氏が示した条件](https://x.com/MKBHD/status/2121420350160302304)には、テキサス州の指定都市での受け取り、走行地域の制限、月額約300ドルの契約がある。今回、新たにイーロン・マスク氏が返信で料金は高すぎると述べ、他車種のFSDと通信料の合計に近い月額約115ドルを目安に挙げた。全米での利用には規制当局の承認が必要とも説明した。新料金の契約条件や適用日、運行地域を広げる日程は示していない。

### Plannotator：エージェントに届く前なら返信を取り消して編集できる

<a id="radar-plannotator-undelivered"></a>

- 出典：Plannotator
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-11-15
- リンク：https://github.com/backnotprop/plannotator/releases/tag/v0.28.65
- 要約：v0.28.65ではエージェントに未配信の返信を取り消し、本文と添付を入力欄に戻せる。修正して送り直すと新しいメッセージになる。待機中の指示を直すための機能で、実行中のタスクや、すでに届いた指示を取り消すものではない。

## 産業とガバナンス

### Grok Imagine：チーム縮小報道から計算資源の配分を考える

<a id="radar-grok-imagine-compute"></a>

- 出典：老范讲故事
- 情報経路：ブログ
- エビデンス区分：見解・推論
- 初出日：2026-11-15
- リンク：https://lukefan.com/2026/11/15/elon-musk-cuts-grok-imagine-team-compute/
- 要約：著者はGrok Imagineのチーム縮小報道を引き、画像・動画生成が他事業と計算資源を取り合っている可能性を指摘した。人員の報道と、計算資源の振り向け先についての推測は別だ。記事には社内での実際の配分を確かめられる資料がなく、サービスが運営を終えたとも判断できない。

## 能力とエビデンス

### Motphysが把持シミュレーションを比較、時間刻みを2ミリ秒から10ミリ秒へ

<a id="radar-motrixsim-step-size"></a>

- 出典：Motphys
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-14
- リンク：https://www.prnewswire.com/news-releases/chinese-team-drops-a-game-changer-motphys-launches-motrixsim-1-0--sparking-industry-buzz-302939513.html
- 要約：ロボットのシミュレーターは連続した動きを小さな時間幅に区切って計算する。刻みを5倍にすると、1秒あたりの計算は500ステップから100ステップに減る。気になるのは、外から力を受けたときに物体が滑り落ちる挙動を扱えるかだ。MotphysはMotrixSim 1.0で、Frankaのアームが異なる形の物体をつかんで外乱に耐えるテストを行い、2ミリ秒と10ミリ秒の両方で合格率が100%だったと報告した。同社の特定のシミュレーションでの結果であり、訓練全体の5倍速や実機の成功率を示すものではない。

## 構築と運用

### Browser Useが成功までのつまずきも記録、39件の判定の元は13回の実行

<a id="radar-browser-use-gotchas"></a>

- 出典：Browser Use
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-11-14
- リンク：https://github.com/browser-use/browser-use/releases/tag/1.0.5
- 要約：Browser Use 1.0.5は既定で利用者が設定したモデルをもう一度呼び出し、作業の履歴やページ、画面画像を課題と照らし合わせる。評価は無効にもできる。最後に成功しても、フォームが入力を拒否したり、サイトが利用を制限したりした経緯が残る。開発チームは実際の実行13回を各3回評価した。障害のあったケースの判定15件では、以前の6件に対して新版は全件で問題を記録した。一方、順調なケースの判定24件でも2件の指摘があった。最終的な成否判定は変わらず、増えたのは原因究明の手がかりだ。再評価を独立した課題数には数えられない。

### Docling、Wordの脚注リンクや外部ページ内の参照位置を変換後も保持

<a id="radar-docling-word-links"></a>

- 出典：Docling
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-11-14
- リンク：https://github.com/docling-project/docling/releases/tag/v2.150.1
- 要約：Docling 2.150.1はDOCX変換で、脚注・文末脚注にあるリンクの宛先や、外部ページの特定の節を示すURL末尾のフラグメントを保持するようにした。段落に設定したアウトラインレベルからも見出しを判別できる。何百ページもある規程を開けるだけの場合と、回答の引用から該当する条文に直接移れる場合では、裏付けを取る手間が違う。更新後は脚注から外部規程の一節を参照する文書で、見出しの階層とリンク先の両方が残るかを確かめたい。

### TensorFold：同じ推論エンジンにOllama互換APIを追加

<a id="radar-tensorfold-ollama"></a>

- 出典：TensorFold
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-11-15
- リンク：https://github.com/ashhart/TensorFold/releases/tag/v1.2.9
- 要約：TensorFold v1.2.9はチャット、生成、埋め込み、一部のモデル照会に対応するOllama互換APIを追加した。従来のOpenAI形式のAPIと同じ推論エンジンを使う。APIが互換でも挙動まで同じとは限らず、移行時にはストリーミング、ツール呼び出し、エラー応答を確かめたい。起動オプションをTOMLファイルに記録し、再利用する機能も加わった。

### Datasette：互換エンドポイントでデータエージェントにローカルモデルを接続

<a id="radar-datasette-local-llm"></a>

- 出典：Simon Willison
- 情報経路：ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-14
- リンク：https://simonwillison.net/2026/Nov/14/datasette-llm/
- 要約：他のDatasetteプラグインが使うモデルを設定するdatasette-llmが、OpenAI互換エンドポイントに対応した。著者はLM Studioで動かしたQwenを、手元のサーバーで動くDatasette Agentにつなぎ、データへの問い合わせに使った。Datasette Liteのブラウザー内で同じモデルが動くという意味ではなく、回答の正確さも測っていない。

<!-- radar-visual:datasette-lm-studio -->
[![lmstudio-qwen、質問、SQLツールが表示されたDatasette Agent](<https://static.simonwillison.net/static/2026/lmstudio-datasette-agent.webp>)](<https://static.simonwillison.net/static/2026/lmstudio-datasette-agent.webp>)

*上部に選択中のモデル名があり、下に質問とSQLツールの実行過程が見える。この接続例を示す画面で、回答精度の試験ではない。 画像出典：[Simon Willison](https://simonwillison.net/2026/Nov/14/datasette-llm/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:datasette-lm-studio -->

### datasette-vega：表やクエリ結果をブラウザー内でグラフにする

<a id="radar-datasette-vega"></a>

- 出典：Simon Willison
- 情報経路：ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-14
- リンク：https://simonwillison.net/2026/Nov/14/datasette-vega/
- 要約：新しいDatasetteのアルファ版に対応するようプラグインが更新された。Datasette Liteでこの種のJavaScriptプラグインを動かせるようになり、デモもLiteに移った。表やクエリ結果から列を選び、Vega-Liteで描画する。言語モデルとは独立した可視化の仕組みで、グラフの生成をエージェントに頼む必要はない。

<!-- radar-visual:datasette-vega-browser -->
[![Datasette Liteで列を選択し、棒グラフを描く画面](<https://static.simonwillison.net/static/2026/datasette-vega.webp>)](<https://static.simonwillison.net/static/2026/datasette-vega.webp>)

*グラフの種類と、航空会社名・死亡者数に関する列を選ぶ例。列を軸に割り当てる操作の実演で、航空会社の安全性ランキングではない。 画像出典：[Simon Willison](https://simonwillison.net/2026/Nov/14/datasette-vega/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:datasette-vega-browser -->

### ByteByteGo：並列処理や独立確認が必要なら複数エージェントに分ける

<a id="radar-agent-control-loops"></a>

- 出典：ByteByteGo
- 情報経路：Newsletter
- エビデンス区分：見解・推論
- 初出日：2026-11-14
- リンク：https://blog.bytebytego.com/p/ep233-kubernetes-explained-for-busy
- 要約：直線的な作業なら、単一エージェントが計画、ツール選択、結果確認を繰り返せる。並列化できる作業や、書き手と切り離した確認が必要な場合は、調整役が担当を振り分ける構成が候補になる。分担には調整コストが加わる。複数構成の精度や費用面の優位を実測で示した記事ではない。

<!-- radar-visual:agent-control-loops -->
[![上は単一エージェントのループ、下は調整役と複数の担当](<https://substack-post-media.s3.amazonaws.com/public/images/5233378c-3c59-40b1-9de2-6515b9d3e928_2484x3002.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/5233378c-3c59-40b1-9de2-6515b9d3e928_2484x3002.png>)

*上は同じエージェントがツール呼び出しを繰り返す構成。下は調査や執筆を別々の担当に分ける構成。実際の費用や精度を比較する図ではない。 画像出典：[ByteByteGo](https://blog.bytebytego.com/p/ep233-kubernetes-explained-for-busy)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:agent-control-loops -->
