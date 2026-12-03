---
title: "AIレーダー日報：2026-12-03"
date: 2026-12-03
category: radar
cadence: daily
radarFormat: 2
lang: ja
draft: true
tags: []
---

対象期間：2026-12-02 12:00から2026-12-03 12:00まで（日本時間、開始時刻を含まず、終了時刻を含む）。

## 今日の重要な変化

- [日本語の音声AIが「Q」を「9」と記録した。EVAの模擬通話では、会話と実際の入力値を突き合わせると誤りが見える。](#radar-eva-multilingual-voice-agents)
- [LangChainが文書アシスタントの主力モデルを切り替えた。質問1,000件当たりで新モデルは12ドル、従来のモデルは20ドル。回答には約2倍の時間がかかった。](#radar-langchain-docs-traces-answer-dpo)
- [MolmoWeb 2のウェブ操作の成功率は強化学習後に64.8%から75.3%へ。有害な依頼の拒否率が伸びたのは、その前の教師あり微調整の段階だった。](#radar-molmoweb-2-live-rl)

## 能力とエビデンス

### 英字のQだと伝えても、音声AIは診断コードに数字の9を入力した

<a id="radar-eva-multilingual-voice-agents"></a>

- 出典：ServiceNow AI Research
- 情報経路：ブログ
- エビデンス区分：著者の研究
- 初出日：2026-12-02
- リンク：https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual
- 要約：ServiceNowが日本語で行ったIT窓口の模擬通話での一幕だ。英字のQも数字の9も「きゅう」と読める。電話の相手は、診断コードの該当箇所が英字だと念を押した。それでも、音声エージェントが問い合わせ票に入力したのは9だった。会話中の訂正と、システムに渡った値を照合して初めて見つかる誤りだ。

研究チームは企業の窓口業務213シナリオを9言語に合わせて作り、6種類のシステムを試した。EVA-Aはタスクの達成度、与えられた情報への忠実さ、音声の忠実な再現を併せて評価する。1回の試行での合格率（pass@1）が英語で上位だったのはCartesia Managed Agents（86%）とElevenAgents（79%）。日本語ではそれぞれ32%と26%で、同じ条件のGemini 3.8 Live Extended Thinking（Low）は50%だった。英語は各シナリオを3回、他の言語は1回ずつ試している。

<!-- radar-visual:eva-japanese-q-nine -->
[![EVAの日本語模擬通話で文字Qと指定されたのに数字9を診断コードへ送った例](<https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/NgNwFI9wZm0I5mlQqoVsb.png>)](<https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/NgNwFI9wZm0I5mlQqoVsb.png>)

*2段の診断コードを比べると、赤い箇所だけがQから9に置き換わっています。同音で混同し得ても、発信者は文字と明示しており、ツールには誤った値が送られました。下の3項目は文字起こし、忠実性、訂正による会話の進展を別々に確認し、流暢さだけでは評価しません。 画像出典：[ServiceNow AI Research / EVA-Multilingual](https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:eva-japanese-q-nine -->

### MolmoWeb 2、ウェブ操作の成功率と有害な依頼の拒否率は異なる学習段階で向上

<a id="radar-molmoweb-2-live-rl"></a>

- 出典：Ai2 / AllenAI
- 情報経路：ブログ
- エビデンス区分：著者の研究
- 初出日：2026-12-02
- リンク：https://huggingface.co/blog/allenai/molmoweb2
- 要約：Ai2はウェブを操作するエージェントを3サイズで公開し、学習データとコードも提供した。実際のサイトで課題をこなすOnline-Mind2Webで、27Bモデルの成功率は教師あり微調整後に64.8%だった。サイトを操作させ、一連の手順で目的を達成できたかを報酬にして強化学習すると、75.3%に上がった。

別の評価では有害な依頼を111件与え、エージェントが自ら断った場合と、サイト側に阻まれて失敗した場合などを区別する。27Bの拒否率が61.9%から95.5%に上がったのは、第2段階の教師あり微調整の後だ。この段階では約4,000件の拒否例に加え、より難しいウェブ操作の課題も学んでいる。その後の強化学習でタスクの成功率は伸びたが、拒否率は95.5%のままだった。

<!-- radar-visual:molmoweb2-refusal-stages -->
[![MolmoWeb 2 27Bの学習3段階での有害依頼の拒否率は61.9%、95.5%、95.5%](<https://www.datocms-assets.com/64837/1796195576-image5.png>)](<https://www.datocms-assets.com/64837/1796195576-image5.png>)

*横軸の3段階を見ると、拒否率が上がったのは拒否例を追加した第2段階の教師あり微調整で、強化学習後は同じ値を保っています。WebTailBench-Refusalsで有害な依頼を断れた割合であり、ウェブのタスク成功率や実運用の安全保証ではありません。 画像出典：[Ai2 / MolmoWeb 2](https://huggingface.co/blog/allenai/molmoweb2)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:molmoweb2-refusal-stages -->

## 構築と運用

### LangChainが文書アシスタントを刷新、質問1,000件当たり8ドル安く

<a id="radar-langchain-docs-traces-answer-dpo"></a>

- 出典：LangChain Labs
- 情報経路：ブログ
- エビデンス区分：著者の実測
- 初出日：2026-12-02
- リンク：https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces
- 要約：ざっと検索しただけで「その機能はない」と断言する。LangChainが学習時に退けた回答の約5件に1件が、この種の誤答だった。自社アシスタントの実際の利用記録から問題を作り、GLM 5.3 Flashの最終回答を2つずつ比べ、どちらが良いかを学習させた。検索手順は直接採点していないが、微調整後のツール呼び出しは元のモデルより33%増えた。

本番の問い合わせは3モデルへ均等に振り分けた。質問1,000件当たりの費用は、従来の主力Gemini 3.5 Flash Liteが20ドル、微調整前のGLMが9ドル、微調整版が12ドル。追加の質問があった会話は微調整版の群で36%、従来モデルの群で41%だった。応答時間は従来の約2倍。それでも微調整版を採用した理由として、チームは、存在しないAPIを信じて開発者がコードを書いてしまう損失の大きさを挙げている。

### RampではAIがコードをレビューする。マージボタンを押すのは誰か

<a id="radar-ramp-inspect-review-buddy"></a>

- 出典：The Pragmatic Engineer / Ramp
- 情報経路：ポッドキャスト、Newsletter
- エビデンス区分：著者の説明
- 初出日：2026-12-02
- リンク：https://newsletter.pragmaticengineer.com/p/how-ramp-builds-with-ai
- 要約：エンジニアがプルリクエスト（PR）をレビュー可能にすると、Review Buddyが実装とは別のInspectセッションを開き、変更を読んでコメントする。実装側は指摘に応じて修正したり、判断を説明したりできる。フロントエンドでは、別のテスト用エージェントがデモ環境で画面を操作し、修正前後を撮影する。担当者によると、マージ済みのフロントエンドPRのほぼすべてで、この画像を見比べられる。

Rampの担当者2人によると、一部のPRは3つ目のInspectセッションに送られ、もう1人の承認が必要かどうかをStamp Buddyが判断する。人によるレビューが常に必要なコード領域もある。追加承認を省ける場合も、マージボタンを押すのはエンジニアだ。インタビューの49分32秒からがレビューの手順、52分17秒からが最終的なマージの責任についての説明だ。

### 請求書JSONの形式適合率は62%から82%へ。金額の正しさは別に検証する

<a id="radar-dailydose-grpo-json-schema"></a>

- 出典：Daily Dose of Data Science / Avi Chawla
- 情報経路：Newsletter、ブログ
- エビデンス区分：著者の実測
- 初出日：2026-12-03
- リンク：https://blog.dailydoseofds.com/p/training-an-llm-to-generate-reliable-897
- 要約：Avi Chawla氏は請求書から項目を抽出する200件の指示でQwen3-8Bを微調整した。1問につき4つの回答を生成し、得点の高い回答を優先して学ぶGRPOを使う。JSONとして読み込めなければ0点、読み込めても項目の定義に合わなければ0.5点、構造と型がそろえば満点だ。

学習に使わなかった50問では、JSON Schemaに適合した回答が62%から82%に増えた。たとえば請求額120を210と転記しても、ほかの項目と構造が条件を満たせば満点になる。経理に渡せる精度を知るには、金額、通貨、日付、取引先を元の請求書と照合する評価が別に要る。

<!-- radar-visual:grpo-local-remote-loop -->
[![GRPOの手元のPythonループが方策学習、任意の参照モデル、推論環境をつなぐ4手順の図](<https://substack-post-media.s3.amazonaws.com/public/images/30ecb68b-fa0c-4782-9e22-08547af1db5e_680x390.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/30ecb68b-fa0c-4782-9e22-08547af1db5e_680x390.png>)

*番号を追うと、手元のPythonが候補を生成させ、方策の学習計算を依頼し、新しい重みを保存・同期してから再び候補を生成します。参照モデルの学習器は任意と明記されています。手元で制御していても重い計算はリモートH200で行い、ノートPCだけでこの学習を実行する図ではありません。 画像出典：[Daily Dose of Data Science / Avi Chawla](https://blog.dailydoseofds.com/p/training-an-llm-to-generate-reliable-897)。画像をクリックすると原寸で表示します。*
<!-- /radar-visual:grpo-local-remote-loop -->

## プロダクトと実際の導入

### 登壇前日、dotが気づいた37枚目のスライド。ファイルサイズの条件が逆だった

<a id="radar-leave-a-nest-dot-human-approval"></a>

- 出典：OpenAI / Leave a Nest
- 情報経路：公式
- エビデンス区分：公式発表
- 初出日：2026-12-02
- リンク：https://openai.com/business/customer-stories/leave-a-nest/
- 要約：リバネスのCIO、George Yoshida氏は、1 MB未満のHTMLファイルをSlackのモバイルアプリで開けると社内で確認していた。ところが登壇資料の37枚目には「1 MB以上」と残っていた。OpenAIが公表した導入事例によると、同氏が使うOpenAIのAIアシスタント「dot」は自ら食い違いに気づき、差し替え案と、間に合わなかった場合に壇上で訂正する言い方を知らせた。dotの通知には、スライドには手を加えていないとも記されていた。

同社ではdotが設定を書き換える場面もある。社員がSlackでChatGPTの利用上限引き上げを申請すると、Yoshida氏が1件ずつ確認し、承認したものをdotに変更させる。

## 産業とガバナンス

### OpenAIの企業ユーザー、先端推論モデルに送るリクエストの割合が上昇

<a id="radar-openai-frontier-reasoning-demand"></a>

- 出典：OpenAI Economic Research
- 情報経路：公式
- エビデンス区分：著者の研究
- 初出日：2026-12-02
- リンク：https://openai.com/index/the-demand-for-frontier-intelligence/
- 要約：OpenAIは4月20日から11月22日までの自社サービスの利用を集計した。調査対象のアクティブな企業ユーザー1人当たりで、先端推論モデルへの週次リクエストは期初の3.5倍になった。全モデルを同じ条件で数えると1.4倍。仕事で送るリクエストのうち、先端推論モデルに向かう割合が増えたことになる。

モデルの性能向上と利用の伸びは、どこまで連動したのか。19部門について、GPT-5.5からGPT-5.6へのGDPvalのスコア改善幅と、各部門で推論モデルに送ったリクエストの割合の伸びを比べると、相関係数は0.34だった。19部門の間で見られた相関は限定的で、記事本文に統計的有意性の記載はない。期間中には新モデルも登場しており、性能向上がどれだけ利用を押し上げたかは、この数字だけでは判断できない。

## 深掘り

### 図表の小さな文字は、モデルに届くまでにどれだけ残るのか

<a id="radar-bytebytego-visual-embeddings"></a>

- テーマ：能力とエビデンス
- 出典：ByteByteGo
- 情報経路：Newsletter、ブログ
- エビデンス区分：著者の説明
- 初出日：2026-12-02
- リンク：https://blog.bytebytego.com/p/how-llms-see-a-picture
- 要約：ByteByteGoの入門記事は、細かな文字を読み損ねた図表と一緒に読むと分かりやすい。よく使われる構成では、画像を小さな領域に分け、視覚エンコーダーが特徴を取り出し、接続層が言語モデルに渡せるベクトルへ変換する。先に説明文を作らなくても、位置や形の情報を伝えられる。

領域の大きさが固定なら、画像の幅と高さをそれぞれ2倍にすると、元の領域数は4倍になる。実際には画像の縮小や特徴の圧縮が加わることもある。小さな文字が読めないときは、同じ図表の全体と一部を切り出した画像をそれぞれ入力し、どちらなら読み取れるかを試せる。

### 細胞を完全に予測できたら、次に選ぶ実験は変わるか

<a id="radar-sri-kosuri-experiment-selection"></a>

- テーマ：構築と運用
- 出典：Latent Space / Sri Kosuri（Octant Bio）
- 情報経路：ポッドキャスト
- エビデンス区分：見解・推論
- 初出日：2026-12-02
- リンク：https://latent.space/p/why_llms_may_get_the_scientific_method_before_they_get_biology_sri_kosuri_octant/
- 要約：Octant共同創業者のSri Kosuri氏が、インタビューで「仮想細胞」に問いを投げかけた。ある介入後の遺伝子発現を完全に予測できたとして、限られた予算の中で次に優先する実験は変わるのか。すでに分かったことを整理する段階から、その情報で次の判断を改善する段階へどう進むか、という問いだ。

同氏のチームでは、候補や測定記録を社内ソフトにまとめ、研究者が検討するための手がかりを示している。エージェントと熟練した研究者にそれぞれ次の一手を選ばせ、結果を比較するのは、今後試したいという検証案だ。予算配分について語るのは番組の1時間6分49秒から。熟練した研究者との比較を提案するのは1時間8分33秒からで、結果はまだ出ていない。
