---
title: "AIレーダー日報：2026-11-24"
date: 2026-11-24
category: radar
cadence: daily
radarFormat: 2
lang: ja
draft: false
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-24.ja-infographic.webp
---

対象期間：2026-11-23 12:00から2026-11-24 12:00まで（日本時間、開始点を含まず終了点を含む）。

## 今日の重要な変化

- [フアン氏が復帰しても取締役会の調査は続く](#radar-nvidia-board-reinstatement)
- [AmazonがDecartの技術購入で契約、取引の完了はこれから](#radar-amazon-decart-stack)
- [GLM-5.4とRoboTrack：計算の深さと実環境での操作を別々に検証](#radar-glm-loop)

## 産業とガバナンス

### NVIDIA取締役会がフアン氏の復職を決定。独立取締役の調査は継続

<a id="radar-nvidia-board-reinstatement"></a>

- 出典：NVIDIA
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-23
- リンク：https://nvidianews.nvidia.com/news/nvidia-board-reinstates-jensen-huang-as-president-ceo-and-board-director
- 要約：NVIDIAは11月23日、取締役会の全会一致の決定で、ジェンスン・フアン氏が同日付で社長、CEO、取締役に復帰したと発表した。取締役会議長はハーベイ・ジョーンズ氏が続投し、暫定CEOを兼ねていたコレット・クレス氏は引き続きCFOを務める。人事が決まっても、フアン氏を巡る報道について独立取締役で構成する委員会の調査は続く。別に設けた国家安全保障・輸出管理委員会が貿易規制の順守などを監督する。取締役会の指名・企業統治委員会に報告する最高コンプライアンス責任者の人選も始めた。

### Amazon、Decartの最適化技術を買い取る契約。取引の完了には当局の承認が必要

<a id="radar-amazon-decart-stack"></a>

- 出典：Amazon
- 情報経路：公式
- エビデンス区分：公表資料
- 初出日：2026-11-23
- リンク：https://www.aboutamazon.com/news/company-news/amazon-decart-ai-optimization
- 要約：Amazonは11月23日、Decart Optimization Stackを支える独自技術の購入契約を結んだと発表した。共同創業者3人と研究・開発チームの受け入れも計画する。両社は2025年からTrainiumで協業しており、モデルの実行方法とチップの特性を合わせて調整し、同じハードウェアで学習や推論を速める狙いだ。発表したのは技術の取得と人材の受け入れで、取引の完了には規制当局の承認などが必要になる。利用者が一律に見込める費用削減率も示していない。

## プロダクトと実際の導入

### Ladybird初のalpha：Agentによるテスト補完はブラウザの安全性検証を代替しない

<a id="radar-ladybird-alpha"></a>

- 出典：Simon Willison
- 情報経路：ブログ
- エビデンス区分：著者の実測
- 初出日：2026-11-23
- リンク：https://simonwillison.net/2026/Nov/23/ladybird/
- 要約：LadybirdはmacOSとLinuxで直接インストールできる最初のalphaを公開しました。Simonは動画圧縮やPyodideなど複数のWebAssemblyツールを試し、動作する例に加え、Service Workerのメソッド不足でDatasette Liteが起動しない例も記録しています。記事は10月にコーディングAgentでWeb Platform Testsの未実装機能を補い、多数の項目が通るようになった開発も振り返ります。これは過去の開発背景で、今日追加されたテスト成績ではなく、ブラウザ全体が他製品より信頼できる証明でもありません。プロジェクトは、alphaではクラッシュや動かないサイトがあり、現時点で安全性を約束しないと明示しています。独立ブラウザエンジンを試しやすくする公開ですが、機能テストの合格を敏感なアカウントへのログインの安全保証に置き換えてはいけません。

### Google Personal Intelligence：Walletから開始、DriveとGeminiの文脈連携は後続

<a id="radar-personal-search"></a>

- 出典：Google / Robby Stein
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-23
- リンク：https://blog.google/products-and-platforms/products/search/google-search-personal-intelligence-apps/
- 要約：Googleは検索AI ModeのPersonal Intelligenceで、任意接続できるアプリを拡大します。Walletは発表日から展開開始、DriveとGeminiアプリの文脈接続は今後数週間の予定で、三つが同時に全面提供されたわけではありません。個人設定で接続を個別にオン・オフできます。公式によるとWallet接続は口座情報を読むだけで、お金の移動、管理、投資はできません。Driveは文書、表計算、PDFの背景情報を提供し、Geminiと検索は両側の会話文脈をつなぐ計画です。個人の背景を繰り返し説明する負担を減らせますが、請求分析や特典の助言は元の記録と適用条件に照らす必要があります。データを読めることは、結論の正確性や代理取引の権限を意味しません。

### Richpanelの顧客事例：深い推論でツールを構築し、経済的なモデルで対話を運用

<a id="radar-richpanel"></a>

- 出典：OpenAI / Richpanel
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-11-23
- リンク：https://openai.com/business/customer-stories/richpanel-ai-customer-support/
- 要約：OpenAIの顧客事例は、カスタマーサポートAgent向けのツールと手順を先に整えるRichpanelのBoss AIを紹介します。構築層にはGPT-6 AstraとGPT-6.1 Sol、大量の前線対話にはGPT-6 Lunaなどを使い、正確性と一回の対話コストに応じて役割を分けます。CEOは2026年10月の取材時点で、過去6か月に約300件を導入し、同社の「30日以内に50%自動化、達しなければ返金」という約束をすべてで満たしたと述べています。これはベンダーと顧客の自己申告で、11月に新測定した成果ではありません。共通のタスク難度、自動化率の分母、独立した対照条件は示されず、他社も同じ結果を得られる保証にはなりません。

## 能力とエビデンス

### GLM-5.4：共有層の反復で計算を深める、重みの公開は今後

<a id="radar-glm-loop"></a>

- 出典：Simon Willison / Z.ai
- 情報経路：ブログ、公式
- エビデンス区分：著者の実測
- 初出日：2026-11-23
- リンク：https://simonwillison.net/2026/Nov/23/glm-54/
- 要約：Z.aiはGLM-5.4を発表しました。Loop Transformerにより、重みを共有する層のまとまりを複数回実行し、隠れ状態を改良して、対応するパラメータを増やさず有効な計算の深さを増します。SimonはCoding PlanのキーでResponses互換APIを実際に呼び、LLMプラグインを作りました。確認できるのはその呼び出し経路であり、総合的なコーディング評価ではありません。推論設定別のSVGペリカンを比較し、前世代と画質が近いと述べていますが、一般的な性能順位は導けません。公式が案内する入口はCoding Plan、ZCode、チャットで、通常APIは今後の予定、重みも安全性強化後に公開予定です。「契約して使える」と「重みをダウンロードできる」は別です。反復は計算を消費し、長すぎる思考に陥る場合もあると公式は認めています。

### RoboTrack：雑然とした環境や遮蔽を含むロボット操作動画で点追跡を評価

<a id="radar-robotrack"></a>

- 出典：Ai2 / Hugging Face
- 情報経路：ブログ、公式
- エビデンス区分：著者の研究
- 初出日：2026-11-23
- リンク：https://huggingface.co/blog/allenai/robotrack
- 要約：Ai2はロボット操作の点追跡に向けたベンチマーク、シミュレーション訓練データ、モデルを公開しました。RoboTrack-Benchは307本の実動画と人手で検証した2,522本の軌跡を含み、ロボットと人の手、多様な視点、遮蔽を扱います。RoboTrack-15MはMolmoSpacesの模擬操作から1,500万本の訓練軌跡を生成したもので、1,500万本の動画ではありません。著者によると、既存追跡器は従来の実ロボット基準より新基準で低い成績となり、模擬操作データを混ぜた訓練で実動画の成績が改善しました。ピペット操作では配置を変えた20試行中、点追跡が17回、物体マスクが8回、光フローが5回、全工程を完了しました。特定タスクの小規模な著者実験で、ロボット一般の成功率ではありません。長い遮蔽、小物体、再出現点の定位は課題で、RoboTracker-Warpの重みは非商用限定です。

<!-- radar-visual:robotrack-overview -->
[![RoboTrackの模擬軌跡による訓練、実動画の評価、ピペット操作への応用の関係図](<https://www.datocms-assets.com/64837/1795407698-robotrack-blog-draft-google-docs-image-2.png>)](<https://www.datocms-assets.com/64837/1795407698-robotrack-blog-draft-google-docs-image-2.png>)

*左上は訓練用の模擬点軌跡、右上は人手検証済み実動画による評価、下段は示範から実行へ進むピペット操作です。訓練データと評価動画は別の役割で、矢印はあらゆる実ロボットへの無条件な転移を意味しません。 画像出典：[Ai2 / RoboTrack](https://huggingface.co/blog/allenai/robotrack)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:robotrack-overview -->

## 構築と運用

### Codex 0.172.0、再開時に作業ディレクトリと権限も復元

<a id="radar-codex-resume-roots"></a>

- 出典：OpenAI / Codex
- 情報経路：GitHub
- エビデンス区分：プロジェクト説明
- 初出日：2026-11-24
- リンク：https://github.com/openai/codex/releases/tag/rust-v0.172.0
- 要約：中断したコーディング作業で会話を復元しても、別のディレクトリから処理が始まれば結果は変わる。新版のcodex exec resumeは、保存していたサンドボックス権限、作業ディレクトリ、ワークスペースのルートを復元する。明示的に上書きした設定があればそちらを優先する。標準入出力で通信する任意のMCPサーバーは、ツール一覧がキャッシュされていれば、原則として初回のツール呼び出しまで起動を待つ。一覧に名前があってもプロセスが動いているとは限らず、実際に利用できるかは最初の呼び出しで分かる。

### Shirudo：承認したeBPF shieldで脆弱な経路を一時的に遮断

<a id="radar-shirudo"></a>

- 出典：OpenAI / Cisco
- 情報経路：公式、GitHub
- エビデンス区分：公式発表
- 初出日：2026-11-23
- リンク：https://openai.com/index/introducing-shirudo/
- 要約：OpenAIとCiscoはLinuxランタイムShirudoをオープンソース化しました。恒久パッチのテストと展開を待つ間、稼働中のシステムに一時的な防護を追加する仕組みです。チームはCodexで入力チェックを生成し、制御されたJava4Shellテストで稼働中のElasticsearchプロセスに付加し、サービスを再起動せず、その攻撃を遮断しました。eBPFで特定の挙動を観察・制限し、正当な負荷への影響を評価した後、安全担当者が展開を判断します。読み込み前にshieldの署名を確認し、カーネルの検査とTPMの記録で検証を支えます。テストを省く自動パッチ機能ではなく、一つの実演から全脆弱性を防げるとも言えません。一時的なshieldと根本原因を直す恒久パッチは別の仕事です。

### Switch AIの実演：修正と別作業ディレクトリでのレビューを同じSlackスレッドへ

<a id="radar-switch-room"></a>

- 出典：Daily Dose of Data Science / Avi Chawla
- 情報経路：Newsletter、ブログ
- エビデンス区分：著者の実測
- 初出日：2026-11-23
- リンク：https://blog.dailydoseofds.com/p/youre-using-coding-agents-at-half
- 要約：Switch AIとの協力記事であるこのチュートリアルは、Claude Codeの修正役とCodexのレビュー役を同じSlackのBug Triageルームにつなぎます。報告後、修正役が再現、回帰テスト追加、ブランチ修正を行い、別checkoutのレビュー役に確認を依頼するため、報告、変更、結論がチームに見えます。Socket Modeでローカルホストと接続し、このための公開URLは不要です。Agentはそのマシンの既存ログインを使い、ホストがスリープするかコンソールを閉じると応答が止まります。著者は事前にページ分割のバグを入れた小さなデモリポジトリで一連の作業を実行しました。ただし「レビュー役は編集しない」はルーム指示による約束で、技術的な読み取り専用制約ではありません。価値は文脈の手動転送を減らす点で、生産環境の修正の正しさや権限分離を保証しません。

<!-- radar-visual:switch-shared-thread -->
[![端末間でdiffと指摘を人が転送する左側と、同じSlackルームで報告・修正・レビューする右側](<https://substack-post-media.s3.amazonaws.com/public/images/02a95fad-d546-49e7-8319-eef58ab7a29d_2752x1536.jpeg>)](<https://substack-post-media.s3.amazonaws.com/public/images/02a95fad-d546-49e7-8319-eef58ab7a29d_2752x1536.jpeg>)

*左では人が二つの端末間で変更と指摘を運び、同僚に全体が見えません。右では報告、ブランチ修正、Codexレビューを一つのスレッドへ集めます。改善するのは作業の可視性で、レビュー指示が技術的な読み取り専用隔離になったわけではありません。 画像出典：[Daily Dose of Data Science / Avi Chawla](https://blog.dailydoseofds.com/p/youre-using-coding-agents-at-half)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:switch-shared-thread -->

### DoorDash Dispatch：調整と計算を分けても、分割境界をまたぐ全体調整を残す

<a id="radar-dispatch"></a>

- 出典：ByteByteGo
- 情報経路：Newsletter、ブログ
- エビデンス区分：見解・推論
- 初出日：2026-11-23
- リンク：https://blog.bytebytego.com/p/doordash-dispatch-building-a-lightning
- 要約：ByteByteGoはDoorDashの配送割当アーキテクチャを解説しています。調整層が全体の物流状態、業務ルール、仕事の分割を管理し、ステートレスな計算ノードが必要な局所情報を受け取って経路候補を生成・評価し、最後に全体調整と採点で割当を決めます。地理的な事前クラスタリングと精緻化で部分問題を小さくしますが、近隣の注文と配達員の関係を任意に切り離すわけではありません。頻繁なモデル評価はノード内のONNX Runtimeで、重く低頻度の方策評価は遠隔サービスで処理します。導入はシャドーテスト後に本番switchback実験へ進みます。前者は新システムの判断を実行しないため、実際の結果の検証を代替しません。公開技術資料を整理した記事で、本誌による独立再現ではありません。注目点は容量数値の転用ではなく、状態の責任、分割境界、段階的検証です。

<!-- radar-visual:dispatch-parallel -->
[![単体の逐次配送割当と、調整層が計算ノードへ分配して全体最適化する構成の比較](<https://substack-post-media.s3.amazonaws.com/public/images/901e9894-e76a-4af9-91d7-0e2a1badd0f5_4776x2152.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/901e9894-e76a-4af9-91d7-0e2a1badd0f5_4776x2152.png>)

*左は候補生成、経路評価、最適化を一つのノードで逐次実行し、右は調整層による分配、並列計算、分割境界をまたぐ統合と全体最適化へ進みます。ノード増加だけでは不十分で、局所判断の衝突を防ぐ全体調整が残されています。 画像出典：[ByteByteGo](https://blog.bytebytego.com/p/doordash-dispatch-building-a-lightning)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:dispatch-parallel -->

### Every：複数Agentの並列化後は、人の注意力と判断の入口を管理する

<a id="radar-agent-attention"></a>

- 出典：Every / Arielle Shipper
- 情報経路：Newsletter、ブログ
- エビデンス区分：著者の説明
- 初出日：2026-11-23
- リンク：https://every.to/p/your-ai-agents-can-multitask-can-you
- 要約：Arielleは同僚9人に、多数のAgentを使う利点と文脈切り替えの負担を聞きました。共通する工夫は一律にスレッドを増やすことではなく、「仕事・実行場所・待っていること」を一覧にし、自動テストで判断できる仕事と、本人の美意識や戦略判断が必要な仕事を前もって分け、人が決める事項を一つの入口へ集約することです。主プロジェクト一つと副プロジェクト一つに絞る人も、もっと多く並行する人もおり、最適並列数を求めた実験ではありません。公開や購入など外部に影響する決定は人が確認し、簡報は成果、停滞箇所、必要な決定を示します。全セッションを巡回し続ける方式ではありません。記事は状態確認がtokenを消費しすぎた試みも記録しており、特定の編成システムが問題をすべて解決したとは示していません。
