---
title: "AIレーダー日報：2026-11-29"
date: 2026-11-29
category: radar
cadence: daily
radarFormat: 2
lang: ja
draft: false
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-29.ja-infographic.webp
---

対象期間：2026-11-28 12:00から2026-11-29 12:00まで（日本時間、開始を含まず終了を含む）。末尾の二本は初出日または確認日を残した深掘りで、新規公開とは区別します。

## 今日の重要な変化

- [Sakana AIが自社環境で動く小型モデルから始める理由](#radar-sakana-sawara-local)
- [仲介サービスが止まっても、同じターンを再開できる条件](#radar-qwen-broker-resume)
- [コードで描く図：文字と部品を個別に直せるが、画面の点検は省けない](#radar-simon-editable-visuals)

## 産業とガバナンス

### Sakana AIのSawara、まず小型版で顧客の自社環境での運用を目指す

<a id="radar-sakana-sawara-local"></a>

- 出典：TechCrunch / Kate Park
- 情報経路：報道
- エビデンス区分：取材調査
- 初出日：2026-11-28
- リンク：https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/
- 要約：11月28日掲載のTechCrunchの取材で、Sakana AI共同創業者のデイビッド・ハCEOは、日本の顧客が求める条件に学習データの監査、用途別の調整、自社環境への設置を挙げた。既存のFuguは仕事に合わせて複数モデルを束ね、Namazuは公開済みの重みを日本語向けに調整している。準備中のSawaraでは基盤モデルの事前学習から取り組む。2027年初めにまず自社環境で動かしやすい小型版を出し、続いて大型版を開発する計画で、長期的には製造業での活用をにらむ。自前のモデルだけで海外技術への依存をなくせるわけではないとも述べた。

## 構築と運用

### Qwen Code 0.29.0、仲介サービスの切り替え後に元のターンを確認して再開

<a id="radar-qwen-broker-resume"></a>

- 出典：Qwen Code
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-11-28
- リンク：https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0
- 要約：ツールが結果を返した直後に、作業を仲介するサービスが止まったとする。最初からやり直すと、外部の状態を変える操作を二度実行しかねない。Qwen Codeは管理下のタスクに別の復旧経路を加えた。稼働を続ける実行側がツールの結果を記録し、元の指示、結果、チェックポイントを照合したうえで、条件がそろえば同じターンから再開する。対象は仲介サービスの切り替えに伴う中断であり、外部システムが重複した依頼を識別できるかは別に確かめる必要がある。

### LiteLLM、失敗したリクエストが利用集計に費用ゼロの行として残る問題を修正

<a id="radar-litellm-failed-usage"></a>

- 出典：BerriAI / LiteLLM
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-11-28
- リンク：https://github.com/BerriAI/litellm/releases/tag/v1.108.21
- 要約：リクエストのログと日々の利用実績を突き合わせると、費用ゼロの行が残ることがあった。LiteLLMの長期サポート版1.108.21は失敗したリクエストがこうした行として記録される問題を修正した。同じ修正は1.111.1にも入っている。行数で利用回数を集計すると、失敗を成功分に含めかねない。過去のデータを照合する際は、まず成否を分けてから費用を確認したい。今回変わるのはログと集計の扱いで、提供元の料金改定や過去分の自動再計算は発表されていない。

### Deep Agents 0.7.43、ドットで始まるファイルも権限ルールの照合対象に

<a id="radar-deepagents-dotfiles"></a>

- 出典：LangChain / Deep Agents
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-11-28
- リンク：https://github.com/langchain-ai/deepagents/releases/tag/deepagents%3D%3D0.7.43
- 要約：通常のファイルには権限ルールが効いても、名前がドットで始まる隠しファイルでは結果が違う場合があった。Deep Agentsはこの照合処理を修正した。ルールが照合する対象の修正であり、隠しファイルの読み取りを一律に許可したり禁止したりする変更ではない。実際の設定情報を含まない例を使い、許可と拒否の両方を確かめられる。同じ版では、メモリーファイルのMarkdownコード中にあるHTMLコメントの記法も保持し、読み込み時にコード例が変わらないようにした。

### OpenClaw、データベースのバックアップ検査をコピー側に移して稼働中の負担を軽減

<a id="radar-openclaw-sqlite-backup"></a>

- 出典：OpenClaw
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-11-29
- リンク：https://github.com/openclaw/openclaw/releases/tag/v2026.11.11
- 要約：OpenClaw 2026.11.11はSQLiteのバックアップ中に残る負荷を減らした。従来は複製が終わっても、整合性の検査や圧縮の間、本番データベースを読むトランザクションが残った。書き込み自体は続けられても、先行書き込みログからデータベース本体への反映が進みにくくなる。新版は複製の直後に読み取りを終え、その後は専用のコピーを検査する。破損したページが見つかればバックアップの提供は止める。検査を省かず、本番側を使う時間を短くした。

### Simon Willison：コード生成ビジュアルの強みは編集可能性であり、画像モデルの全面代替ではない

<a id="radar-simon-editable-visuals"></a>

- 出典：Simon Willison’s Weblog
- 情報経路：ブログ
- エビデンス区分：見解・推論
- 初出日：2026-11-28
- リンク：https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/
- 要約：Simon Willisonは11月28日の記事で、テキストモデルが生成したカカポ保護のSVGポスターを例に、コード駆動ビジュアルの価値を説明する。文字、レイヤー、構図をSVGツールやコードで精密に直せ、Canvas、Blender、WebGPU、PDFにも展開できる。一方、当時のAI StudioはSVGを描画できず、モデル自身は見た目の誤りを確認できなかったため、作者がスクリーンショットで文字のはみ出しなどを指摘する必要があった。図解、編集可能なポスター、UI、ゲーム素材では作者にとって有望だが、写実画像には専用モデルの役割も残る。全視覚タスクの普遍的な優劣ではなく、編集可能な成果物を重視した実践的見解である。

<!-- radar-visual:editable-svg-poster -->
[![作者が反復修正したカカポSVGポスターのビットマップ表示](<https://static.simonwillison.net/static/2026/kakapo-poster-neon.webp>)](<https://static.simonwillison.net/static/2026/kakapo-poster-neon.webp>)

*SVG作品のプレビューです。見出し、鳥、枠、説明文はコードやベクターツールで個別に直せます。作者は文字のはみ出しをスクリーンショットで指摘しており、一度の生成で点検不要という例ではありません。保護活動の数字は作品の文面で、本号が新たに報告する個体数統計ではありません。 画像出典：[Simon Willison / Gemini SVG poster example](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:editable-svg-poster -->

## 深掘り

### GigaChat 4深掘り：GDNと疎注意を3対1で組み合わせる100万トークン設計

<a id="radar-gigachat4-hybrid"></a>

- テーマ：能力とエビデンス
- 出典：GigaChat team
- 情報経路：ブログ
- エビデンス区分：プロジェクト説明
- 初出日：2026-11-26
- リンク：https://giga.chat/blog/en/posts/gigachat-4
- 要約：11月28日のAINewsで再び紹介されたモデル群について、当日の新規公開ではなく11月26日の原設計を読み返したい。GigaChat 4はGated DeltaNetとDSAを3対1で交互に配置する。前者は固定サイズの再帰状態を保ち、後者は各queryで過去文脈から最大2,048位置を先に選んで主要な注意計算を行い、逐次処理と遠距離参照を組み合わせる。Agent学習でも「ツールを呼んだ」と「状態を正しく変えた」を分ける。模擬店舗の配送日変更なら、コード検査器が注文・日付・規則を確かめる。READMEの1,048,576 token文脈は最終base・指示モデルを指し、中間checkpointは短い場合がある。著者評価は独立再現ではない。708B-A41BはMIT、37B-A4BはNoncommercial License for Individuals 1.0であり、同じ公開ライセンスと一括りにはできない。

<!-- radar-visual:gigachat-sparse-selection -->
[![全注意とDSAの比較：先に文脈位置を選び、主要な注意計算を行う](<https://cdn-app.sberdevices.ru/misc/0.0.0/assets/common/60c46272_gigachat4-habr-6.png>)](<https://cdn-app.sberdevices.ru/misc/0.0.0/assets/common/60c46272_gigachat4-habr-6.png>)

*左は全位置への接続、右はindexerが一部位置を選んでから主要な注意計算を行う経路です。原図はtoken当たり最大2,048位置と記します。DSAの枝の説明であり、文脈全体や全GDN層を2,048 tokenに切り詰める図でも、機器間の速度比較でもありません。 画像出典：[GigaChat team / original release article](https://giga.chat/blog/en/posts/gigachat-4)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:gigachat-sparse-selection -->

### BennyアクセシビリティHub深掘り：デスクトップ基盤、少数スイッチ走査、段階的ゲーム退避

<a id="radar-benny-switch-hub"></a>

- テーマ：プロダクトと実際の導入
- 出典：NARBEHOUSE
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：未確認
- 確認日：2026-11-29
- リンク：https://github.com/NARBEHOUSE/Benny-s-Accessibility-Hub-2.0
- 要約：11月28日のAINewsが紹介した既存プロジェクトを、少数スイッチ入力から使える道具をどう組むかという視点で読み返したい。デスクトップ版はElectron（Node.js＋Chromium）で画面を構成し、一部のシステム機能をWindows専用Pythonプロセスに分ける。直接開けるブラウザー版とは区別が必要だ。2ボタン式キーボードと走査可能なコミュニケーションタイルで、複雑な選択を順番の移動と確定へ置き換え、ゲーム・会話・道具を共通の入口にまとめる。ゲームはWebの最新版を優先し、接続できなければ同期済みの当該ローカルコピーへ移り、両方なければ利用不可と示す。更新性を保ちながら、オフラインの限界も隠さない設計だ。作者はコードとAI支援開発の経験を公開するが、個別用途のソフトウェア例であり、全支援機器・プラットフォーム・プライバシー属性への適合保証ではない。
