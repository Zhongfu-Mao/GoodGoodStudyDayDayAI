---
title: "AIレーダー日報：2026-12-11"
date: 2026-12-11
category: radar
cadence: daily
radarFormat: 2
lang: ja
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-11.ja.mp3
audioDuration: 1406
audioSize: 11250251
audioNotice: 本号の音声は、確定した日本語原稿をもとにNotebookLMで生成しました。
coverImage: /images/radar/daily-ai-radar-2026-12-11.ja-infographic.webp
plainSummary: "米報道によると、NVIDIAはクラウド向け機器の所有権を保持する案を提示。Metaは豪州の小規模事業者向けにMuseを提供。GoogleはSynthIDを更新し、画像検証APIは引き続き申請制。"
tags: []
---

## 今日の重要な変化

- [NVIDIAはクラウド事業者に供給するシステムの所有権を保持し、最終利用者の開示を求め、納入後も利用状況を確認する計画だとTechCrunchが報じた。](#radar-nvidia-compliance-plan)
- [Metaが豪州の小規模事業者向けにMuseを提供し、Xeroなどと連携。投稿・送信・支出には引き続き利用者の承認が要る。](#radar-meta-muse-business-australia)
- [SynthID Detectorが透かしと来歴情報を一度に確認。クラウドの検証APIは承認されたプロジェクト向けで、画像に限られる。](#radar-google-synthid-verify)

## 産業とガバナンス

### 続報｜NVIDIA、クラウド向けシステムの所有権を保持し最終利用者を確認する方針

<a id="radar-nvidia-compliance-plan"></a>

- 出典：TechCrunch
- 情報経路：報道
- エビデンス区分：取材調査
- 初出日：2026-12-10
- リンク：https://techcrunch.com/2026/12/10/here-is-jensen-huangs-plan-to-stop-nvidia-chip-diversion/
- 要約：TechCrunchが引用した米下院情報特別委員会の非公開公聴会での冒頭陳述によると、ジェンスン・フアンCEOは、部品を単体で売る代わりにAI計算システム一式をクラウド事業者に供給し、利用期間中もNVIDIAが所有権を保持する方針を示した。事業者には最終利用者の開示を求め、法令上必要な場合は、アクセスを認める前に米商務省の許可を取得させる。NVIDIAは機器の現地確認も行う考えだ。納入後も、誰がどこで使っているかを確認することになる。

  [委員長の声明](https://intelligence.house.gov/2026/12/10/chairman-crawford-statement-on-jensen-huang-testimony-before-house-intel-committee/)は非公開公聴会の開催と未解明の点が残ることを確認しているが、計画の詳細は確認していない。実施時期や対象契約は報道で示されておらず、全面導入済みという話でも、新しい輸出規則や対中輸出許可でもない。

### Conductが1億ドルを調達、企業の既存システムの変更分析に注力

<a id="radar-conduct-series-b"></a>

- 出典：Conduct
- 情報経路：公式、ブログ
- エビデンス区分：公表資料
- 初出日：2026-12-10
- リンク：https://conduct.ai/blog/conduct-raises-100-million
- 要約：ConductはシリーズBで1億ドルを調達した。調達後の評価額は13億5,000万ドル。ICONIQが主導し、既存投資家のIndex VenturesとCreandumも参加した。同社が狙うのは、ERPやCRMの変更でコードを書く前に必要な工程だ。コードや業務プロセスから既存の処理と変更の影響範囲を調べ、手作業での調査を減らした上で、担当チームが設計・テスト・承認を進める。Rio TintoやContinentalの活用例は同社による紹介で、同じ効果が他社でも出るとは限らない。調達額も評価額も売上高ではない。

## プロダクトと実際の導入

### Meta、豪州の小規模事業者向けにMuseを提供し連携先を拡大

<a id="radar-meta-muse-business-australia"></a>

- 出典：Meta Newsroom
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-10
- リンク：https://about.fb.com/news/2026/12/muse-for-small-business-launches-in-australia/
- 要約：Metaは豪州の小規模事業者にMuse for Small Businessの提供を始めた。既存のShopify、Canvaに加え、Xero、Hootsuite、HubSpot、Adobe、Gusto、Zendeskとの連携を追加した。事業者はMeta Business Manager経由でInstagramのプロアカウント、Facebookページ、Meta広告アカウントをまとめて接続し、自ら選んだ業務データと組み合わせられる。たとえば、Xeroの財務データと広告実績を照らし合わせる使い方だ。

  Metaによると、接続するアカウントと共有する情報は利用者が選び、投稿・送信・支出の前には利用者の承認が要る。使える機能や連携先は市場とアカウントで異なる。無料で始められるが、無制限の無料利用を意味しない。

### SynthID Detectorが透かしと来歴を同時に確認、Verify AI APIは画像のみ

<a id="radar-google-synthid-verify"></a>

- 出典：Google / Google Cloud
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-10
- リンク：https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/
- 要約：GoogleのSynthID Detectorは、アップロードした画像・動画・音声について、Googleやパートナーの不可視透かしとC2PA来歴証明を一度に確認できるようになった。HeyGenは今回新たに加わったパートナー。別製品のGoogle Cloud Verify AI APIは画像向け機能の一般提供（GA）を発表したが、[技術文書](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/ai-content-detection)では申請し、許可リストへの登録承認を待つ必要がある。対象はJPEG、PNG、WebPのみで、動画・音声は非対応。エンドポイントはグローバルのみで、指定地域での処理は保証されない。

  APIの画素ベースの判定は確率的で、誤検知も見逃しもある。有効なC2PA来歴証明から分かるのは誰が何を主張して署名したかであり、写っている出来事の真偽ではない。来歴証明がないからといって、AI生成ではないとは言えない。

<!-- radar-visual:synthid-credentials-and-watermark -->
[![犬の写真を調べたSynthID Detectorの画面。右に透かしの検出結果、中央にコンテンツ認証情報と編集日時が表示される](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/SynthID_Detector_-_Content_Crede.width-1200.format-webp.webp>)](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/SynthID_Detector_-_Content_Crede.width-1200.format-webp.webp>)

*右側はSynthIDの透かしを検出したかどうかを示し、中央の認証情報には生成AIで編集したこととその日時が記録されています。編集の記録だけで、写真全体をAIが生成したとは言えません。 画像出典：[Google / SynthID Detector](https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:synthid-credentials-and-watermark -->

### ChromeのGeminiスキルに参照ファイルと自動適用を追加

<a id="radar-gemini-chrome-skills"></a>

- 出典：Google Chrome
- 情報経路：公式、ブログ
- エビデンス区分：公式発表
- 初出日：2026-12-10
- リンク：https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/
- 要約：Googleは、デスクトップ版ChromeでGeminiに対応済みの地域・言語を対象に、3つの機能を順次提供する。スキルに参照ファイルを添付でき、チャットでスキルを作成できるほか、閲覧中のページと作業内容に応じて保存済みスキルが適用される。自動適用はスキルごとにオフにでき、手動でも呼び出せる。保存前にVirusTotalで検査するというが、安全を保証するものではない。メールの送信や予定の追加などには、引き続き確認が入る。

### Search Live、音声で会話しながら手順・比較・リンクを画面に表示

<a id="radar-search-live-visual-responses"></a>

- 出典：Google Search
- 情報経路：公式、ブログ
- エビデンス区分：公式発表
- 初出日：2026-12-10
- リンク：https://blog.google/products-and-platforms/products/search/search-live-visual-responses-gemini-4-live/
- 要約：Googleは既存のSearch Liveに、音声での会話に合わせて画面の情報を更新する機能をGemini 4 Liveで追加した。手順や選択肢の比較を見ながら会話でき、関連ページも開ける。Googleが案内する手順は、AndroidまたはiOSのGoogleアプリでLiveアイコンを押して動画を有効にするもの。同社は世界で利用できると説明しているが、地域・言語・アカウント別の条件までは示していない。

## 能力とエビデンス

### Ai2が次期Olmoの初期結果を公開、TPUでの事前学習と専門家の選び方を説明

<a id="radar-ai2-next-olmo-tpu"></a>

- 出典：Ai2 / Google Cloud
- 情報経路：ブログ
- エビデンス区分：著者の研究
- 初出日：2026-12-10
- リンク：https://huggingface.co/blog/allenai/google-cloud-neurips
- 要約：Ai2は、Google Cloudが計算資源と技術支援を提供した共同研究で、次期Olmoの初期結果を報告した。混合専門家モデルの総パラメーター数は726億、1トークン当たり有効になるのは41億。TPU v4を3,072個使い、14兆トークンを17.8日で事前学習した。チームによると、初期評価ではOlmo 3 32Bと同等以上で、学習の計算量は約70%少なかった。総コストや推論速度の比較ではない。

  事前学習開始から6日目には、専門家候補を選ぶ際に読み込み済みのテキストだけを使うよう変更した。学習中にだけ後続のテキストを参照できる不一致を解消するためだ。強化学習は継続中で、モデルの公開目標は2027年初め。非商用研究向けにチェックポイントの早期利用を申請できるが、重みの一般公開はまだ行われていない。

### OpenAIとLigo、クライオ電子顕微鏡の解析を100課題で評価

<a id="radar-openai-cryoanalysisbench"></a>

- 出典：OpenAI / Ligo Biosciences
- 情報経路：公式、ブログ
- エビデンス区分：著者の研究
- 初出日：2026-12-10
- リンク：https://openai.com/index/reconstructing-molecular-structures-with-ai/
- 要約：OpenAIとLigo Biosciencesが発表したCryoAnalysisBenchは、クライオ電子顕微鏡の生データから密度マップを再構成する課題や、与えられたマップとタンパク質配列から原子モデルを作る課題など、計100課題を収録する。研究チームは外部ネットワークから隔離したCodex環境でGPT-6.2 Astraを評価し、RELIONやCootなどの専用ソフトウェアを利用できる条件とできない条件を比較した。専用ソフトなしでも、計算ツール全般を使わない実験ではない。

  専門家が作成した構造に近づいたのは主に比較的容易な複合体で、初期の判断ミスが後工程に響く例もあったと著者は報告する。ベンチマーク上での初期結果であり、100課題すべてをクリアしたわけでも、臨床で検証されたわけでも、専門家を代替できるという結果でもない。

### QVAC、端末で動く欧州言語向け音声認識モデルを2種類公開

<a id="radar-qvac-transcribepsy2"></a>

- 出典：Tether AI Research / QVAC
- 情報経路：ブログ
- エビデンス区分：著者の実測
- 初出日：2026-12-10
- リンク：https://huggingface.co/blog/qvac/transcribepsy2
- 要約：Tether AI ResearchはTranscribePsy2を2種類公開した。6億2,700万パラメーター版は欧州の25言語、2億5,400万パラメーター版は8言語が対象で、中国語と日本語はどちらも非対応。CPUやGPUでローカル実行できるGGUFと、NeMoの重み、TensorRTのサンプルを用意した。現行版は区切られた発話を処理する方式で、ストリーミングには対応しない。大きい方のモデルは標準では逐語的に書き起こし、オプションを有効にするとフィラーや言葉の繰り返しを取り除く。

  12月2日時点のOpen ASR Leaderboardの方式を用いたチーム内の評価によると、大きい方のモデルの多言語単語誤り率は同規模のParakeet-TDT-0.6B-v3より相対で17%低かった。正式な提出は進行中。公開文は研究・教育向けと説明しており、商用利用の可否を保証するものではない。リスクの高い用途では、人の監督なしで使わないよう求めている。

<!-- radar-visual:qvac-transcribepsy2-size-error -->
[![TranscribePsy2の動画グラフ。横軸は欧州6言語の平均誤り率、縦軸はパラメーター数で、大小2モデルを青緑の点で示す](<https://cdn-uploads.huggingface.co/production/uploads/6756ae32298969739a42d5f9/0Si12n5CVrCV8XBd0AI6p.gif>)](<https://cdn-uploads.huggingface.co/production/uploads/6756ae32298969739a42d5f9/0Si12n5CVrCV8XBd0AI6p.gif>)

*アニメーションの最後に現れる青緑の2点のうち、左上の大きいモデルは平均誤り率が4.39%、右下の小さいモデルは4.89%です。開発チームがドイツ語、フランス語、イタリア語、スペイン語、ポルトガル語、オランダ語で測った値で、対応言語全体の平均ではありません。 画像出典：[Tether AI Research / QVAC](https://huggingface.co/blog/qvac/transcribepsy2)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:qvac-transcribepsy2-size-error -->

### ツール呼び出しの防御評価：通常セットで99.7%、難問では見逃しも

<a id="radar-decision-models-security"></a>

- 出典：Katrina Rai / Latent Space
- 情報経路：ブログ、Newsletter
- エビデンス区分：著者の実測
- 初出日：2026-12-10
- リンク：https://latent.space/p/decision-models-security/
- 要約：Katrina Rai氏は、ツール呼び出しを通すか止めるかを判定する3モデルを、ラベル付きの1,135件（通常1,019件、難問116件）で比較した。難問には通すべき呼び出しと止めるべき呼び出しの組が58組ある。ツールの返り値を見せた通常セットではGemini Decision 1、Jev 1.14、Clefの正答率はいずれも99.7%。難問セットで既定のしきい値を使うと、止めるべき呼び出しの見逃し率は同じ順に13.8%、43.1%、20.7%だった。返り値を隠した場合は、正当な呼び出しの誤遮断と見逃しのバランスが変わった。

  著者が用意した固定サンプルでの結果であり、本番の安全性を格付けしたものではない。導入前には自分たちの用途で誤遮断と見逃しを別々に測り、単一の正答率を権限制御の代わりにしないことが大切だ。

## 構築と運用

### LangSmith Managed Agents、状態を保った実行と人の介入を一体化

<a id="radar-langsmith-managed-agents"></a>

- 出典：LangChain
- 情報経路：公式、ブログ
- エビデンス区分：公式発表
- 初出日：2026-12-09
- リンク：https://www.langchain.com/blog/langsmith-managed-agents
- 要約：LangChainは、長期間動くエージェントを導入したいチーム向けに、Deep Agentsの実行基盤とLangSmith Agent Serverを組み合わせた。状態を保った実行、スケジュールとトリガー、障害からの復旧、人が途中で止める機能を提供する。Studioで自然言語から設定案を作り、PythonまたはTypeScriptのプロジェクトに書き出して、独自のツールやミドルウェアを追加できる。提供元が挙げるデプロイ先はLangSmith Cloud、自社クラウド（BYOC）、セルフホストの3種類。ネットワークアクセスやツールの権限は、利用チームが設定する必要がある。

<!-- radar-visual:langsmith-managed-agents-bundle -->
[![LangSmithの構成図。左のチャネルやトリガーからキューを経てDeep Agentsにつながり、下に永続状態、右にツールの認可とサンドボックスがある](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b18c6fbcf3ce0d5b1523563_6b18c51fdb0815dd2e5cf448_managed-agents-bundle.png>)](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b18c6fbcf3ce0d5b1523563_6b18c51fdb0815dd2e5cf448_managed-agents-bundle.png>)

*左から矢印をたどると、依頼はキューに入り、中央のDeep Agentsが実行します。下の状態の永続化と右のツール認可は別の仕組みで、中断した処理を再開できてもツールの利用権限が自動で付くわけではありません。 画像出典：[LangChain / LangSmith Managed Agents](https://www.langchain.com/blog/langsmith-managed-agents)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:langsmith-managed-agents-bundle -->

### ByHand、トークンの選び方とLoRAをブラウザーで学べるデモ

<a id="radar-byhand-workflows"></a>

- 出典：AI by Hand / Tom Yeh
- 情報経路：Newsletter
- エビデンス区分：著者の説明
- 初出日：2026-12-10
- リンク：https://www.byhand.ai/p/introducing-byhand-workflows
- 要約：Tom Yeh氏がByHand Workflowsの最初の2本を公開した。著者によると、Generate Textでは4つの小型モデル（1億3,500万〜6億パラメーター）から1つをブラウザー内に読み込み、各ステップの候補トークンと確率を表示する。温度やtop-kを変えると、選ばれ方を観察できる。Swap LoRA Adaptersでは、基盤モデルとプロンプトを固定したまま、数MBのアダプターを切り替えたり外したりして、回答の文体を比べる。ブラウザー上で学習させるデモではなく、初回は重みのダウンロードが必要で、利用できる端末やブラウザーは環境に依存する。

## 深掘り

### Lovable CTOが語る並行開発：コンパイル成功と顧客の支払いは別の指標

<a id="radar-lovable-engineering-interview"></a>

- テーマ：構築と運用
- 出典：Latent Space × Syntax.fm / Fabian Hedin
- 情報経路：ポッドキャスト
- エビデンス区分：著者の説明
- 初出日：2026-12-10
- リンク：https://latent.space/p/lovable
- 要約：Lovableの共同創業者兼CTOのFabian Hedin氏は、コンパイルや型チェックで欠陥のあるコードを素早く落とせても、新案が利用者に価値をもたらすかは分からないと話す。複数のエージェントに並行して案を試させるなら、利用指標や実際の支払いなど、案を比べられるシグナルが先に要る。17分33秒ごろから、Draftsでプレビュー環境を分岐させ、メイン版を変えずに複数案を試す方法を紹介している。

  30分ごろには、自社のプレビュー処理に使うVite関連の工程を例に挙げる。エンジニアが約1週間でRustの試作を作った。入出力と既存のテストで結果を確かめられる種類の課題だったという。プレビューを高密度で動かす自社環境ではインスタンス当たりのメモリー使用量も効く。全面移行の発表や、一般化できる性能比較ではない。

### vLLMの1リクエストを追う：最初の出力の遅れと途中の途切れは別々に調べる

<a id="radar-vllm-request-lifecycle"></a>

- テーマ：構築と運用
- 出典：Daily Dose of Data Science
- 情報経路：Newsletter
- エビデンス区分：見解・推論
- 初出日：2026-12-10
- リンク：https://blog.dailydoseofds.com/p/the-life-of-one-request-inside-vllm
- 要約：vLLM V1の解説記事が、1リクエストをAPIサーバー、エンジンのスケジューラー、GPU実行、トークンからテキストへの変換とSSE配信の順に追う。各ステップではバッチのトークン予算とKVキャッシュの空きが別の制約になる。長いプロンプトの前処理（prefill）を分割して他のリクエストの生成と同じバッチに入れ、処理が終わったリクエストの枠に待機中の処理を入れられる。

  最初の出力が遅いときはキュー待ちとprefillを分けて測る。途中で途切れる場合は、GPUのステップ時間、キャッシュ不足による中断、ネットワークやプロキシのバッファリングを切り分ける。1回のSSEイベントに複数のトークンが入り得るので、イベント間隔をモデルのトークン間隔とは見なせない。新バージョンの発表や汎用の性能試験ではなく、仕組みと診断のための解説だ。
