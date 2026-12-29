---
title: "Gemini Heliumの性能変化とトークンの違い：Gemini 4 Hydrogen比で良くなった点と後退した点"
date: 2026-12-19 16:00:00 +0900
lang: ja
translation_key: gemini-helium
permalink: /ja/posts/gemini-helium/
description: "GoogleのGemini HeliumがGemini 4 Hydrogenより良くなった領域と後退した領域を、ベンチマークの表とグラフで比べてまとめた。"
image:
  path: /assets/img/posts/2026-12-19-gemini-helium-cover.jpg
  alt: ""
toc: true
hidden: true
---

Googleは2026年12月18日、Gemini 4 Hydrogenを5週間で置き換える軽量・高速モデル「Gemini Helium」を公開した。数字の世代名を外して新しい名前を付けたが、土台は前バージョンのHydrogenで、開発者が外部プログラムからモデルを呼び出す通路であるAPI（Application Programming Interface）の価格も入力100万トークン（AIが文章を切って理解する最小単位）あたり$1.50、出力100万トークンあたり$7.50で同じだ。
変わったのは、同じ値段でより高い性能を出すという点だ。既定の思考レベル（答えを出す前にどれだけ長く考えるか選ぶ段階）の`high`で、Hydrogenの最高設定`xhigh`とまったく同じ知能指数（複数の試験をまとめて付けた総合スコア）50を出しながら、出力トークンは40%以上少なく使う。作業あたりのコストも$3.61から$2.28へ約37%下がった。ただ幻覚率（知らない内容をもっともらしく作り上げる割合）は8%から18%へ倍以上に上がり、良くなった面と悪くなった面がはっきり分かれる。

2つのモデルの違いをまず1つの表にまとめると次のとおりだ。

| 区分 | Gemini 4 Hydrogen | Gemini Helium |
| --- | --- | --- |
| リリース時期 | 5週間前にリリース | 12月18日リリース |
| モデルID | `gemini-4-hydrogen` | `gemini-helium` |
| 思考レベル | 4段階（minimalなし） | 5段階（minimal追加） |
| 知能指数 (xhigh) | 50 | 55 |
| 長文脈の正確さ | 58.5% | 86.8% |
| 既定の出力トークン | 基準 | 40%以上削減 |
| 作業あたりのコスト | $3.61 (xhigh) | $2.28 (high) |
| 幻覚率 | 8% | 18% (xhigh) |
| API価格 | $1.50 / $7.50 | 同じ |

ベンチマーク（モデルの実力を測る標準試験）は、点数を付けるハーネスによって同じ試験でも数字が変わるので、比較表にはモデルカードとArtificial Analysisが示した値をそのまま載せたので参考にしてほしい。

## 誰が使えるか？

Gemini HeliumはすべてのGeminiアプリの利用者に開かれているが、**モデルを自分で選べるか**と**Google検索「AIモード」への対応**はメンバーシップによって分かれる。資格のある大学生なら、学生認証を通じて有料メンバーシップのGoogle AI Plusを1年間無料で、しかも何度も申請して使える。

| 区分 | 料金（韓国基準） | Geminiアプリのチャット / タスク | 追加の用途 |
| --- | --- | --- | --- |
| 無料の個人アカウント | 0ウォン | チャットは`自動(Auto)`のみ選択可 / タスクはHelium | 質問に応じてHeliumか軽量モデルを自動割り当て |
| 大学生向け（AI Plus） | **1年間無料**（12/31まで申請、以降は月11,000ウォン） | チャット・タスクとも**Heliumを手動選択**可 | 基本の2倍の使用量、400GBストレージ |
| Google AI Plus | 月11,000ウォン | チャット・タスクとも**Heliumを手動選択**可 | 思考レベル（`低`/`中`/`高`）を直接調節 |
| Google AI Pro | 月29,000ウォン相当（学生割引は月7,300ウォン、最大4年） | Helium + **Neon** | **Google検索「AIモード」**、一部のWorkspace機能 |
| Google AI Ultra | 最上位プラン | Helium + Neon + **Carbon** | Google検索「AIモード」、一部のWorkspace機能 |
| 開発者（AI Studio / API） | **無料枠あり** / 有料 $1.50・$7.50 | `gemini-helium`を直接呼び出し | Antigravityでは無料・Plus・Pro体験の既定モデル |

- **無料の個人アカウントの制約**：Geminiアプリでモデルを直接Heliumに固定できず、`自動`にしかできない。Googleは、簡単な質問には速い軽量モデルを、推論が必要な質問にはHeliumを自動で割り当てて使用量を節約する方式だと案内している。
- **大学生無料・割引の条件**：韓国を含む140か国余りの大学生は**2026年12月31日まで**に、個人のGoogleアカウントでSheerIDの学生認証を済ませればGoogle AI Plusを12か月無料で使える（アメリカの大学生はGoogle AI Proが12か月無料）。学校のメールではなく**個人のGoogleアカウント**で申請する必要があり、登録時に支払い方法の登録が要り、1年後に解約しないと自動課金される。より大きなモデルのNeonと検索AIモードが必要なら、Google AI Proを最大74%割引の月7,300ウォンで最大4年間使える。
- **開発者の無料枠の注意点**：Google AI StudioとGemini APIでは、料金プランなしでも無料枠で`gemini-helium`をすぐテストできる。ただ無料枠に入れたデータはGoogle製品の改善に使われるので、機微な資料は有料枠で扱うほうが安全だ。職場や学校のGoogle Workspaceアカウントは、所属機関のライセンスによって対応状況が変わる。

## 何が変わったか：性能変化を一目で見る

最も大きく向上したのは、25万〜100万トークンの長い文脈を最後まで追いかける能力と、複数段階の業務を自分で処理する自動化だ。しかし画像・動画のように文字でない入力を読むマルチモーダル（文章・画像・動画など複数の入力形態を一緒に扱う能力）の領域と、ターミナル作業の一部は誤差の範囲で差がなかった。知能スコアは全体的に上がったが、幻覚率は大きくなった。

| ベンチマーク | 測定領域 | Hydrogen | Helium | 他のモデル |
| --- | --- | --- | --- | --- |
| GraphWalks (256k~1M) | 長文脈の追跡 | 58.5% | 86.8% | Sonnet 5.5 77.9% · Terra 76.0% |
| AA Index v5.1 (xhigh) | 総合知能指数 | 50 | 55 | Opus 5.5 55 · Sonnet 5.5 52 · Terra 47 |
| AutomationBench v1.5 | 多段階業務の自動化 | 44.0% | 52.0% | Sonnet 5.5 35.0% · Terra 24.0% |
| Agents' Last Exam v1.1 | 知識作業 | 67.3% | 74.3% | Sonnet 5.5 68.8% · Terra 65.0% |
| HLE-Diamond | 科学・推論 | 58.8% | 64.7% | Sonnet 5.5 53.3% · Terra 47.3% |
| Terminal-Bench Science | 科学推論（ターミナル） | 52.9% | 61.0% | Sonnet 5.5 59.9% · Terra 58.3% |
| SWE-sweep (mini-SWE) | エージェント型コーディング | 5.3% | 9.1% | Terra 6.2% · Sonnet 5.5 6.1% |
| AA-Briefcase (Elo) | 知識作業の成果物 | 1,563 | 1,753 | GPT-6.3 Astra 1,751 |
| AA-Omniscience 正確さ | 知っていることの正確さ | 50% | 56% | - |
| AA-Omniscience 幻覚率 | 知らないことを作り上げる | 8% | 18% (xhigh) · 30% (low) · 59% (minimal) | Opus 5.5 50% · GPT-6.2 Sol 55% |
| MKA | マルチモーダル理解 | 53.4% | 53.8% | - |
| Video-MME-v2 | 動画理解 | 64.1% | 64.6% | - |
| Terminal-Bench 4.1 | ターミナル作業 | 59.7% | 60.0% | Sonnet 5.5 63.9% · Terra 53.3% |

表の中でSonnet 5.5はClaude Sonnet 5.5、Opus 5.5はClaude Opus 5.5、TerraはGPT-6.1 Terraだ。Elo（チェスのように実力の点数を付ける方式）とAA Index（Artificial Analysisが複数の試験をまとめて付ける総合スコア）は%ではなく点数で書いた。Terminal-Bench 4.1はモデルカード基準の数値で、Artificial Analysisは別のハーネスでHydrogen 55%→Helium 62%と測っていて数字が違う。AA-Omniscienceの正確さと幻覚率はArtificial Analysisが公開した評価値だ。

![Gemini HydrogenとHeliumの主要ベンチマーク比較棒グラフ](/assets/img/posts/2026-12-19-gemini-helium-benchmark-chart.png)

*Gemini Helium(xhigh)とGemini Hydrogen(xhigh)の主要ベンチマークの比較。薄い灰色の棒がHydrogen、青緑色の棒がHelium。*

### 大きく伸びた領域

**長文脈の追跡**が最も目立つ。25万〜100万トークンを入れ、前半と後半の関係を追うGraphWalksでHydrogen 58.5%からHelium 86.8%へ28.3%p跳ね、Claude Sonnet 5.5（77.9%）やGPT-6.1 Terra（76.0%）も上回った。Heliumは入力・思考・出力が104万トークン前後のコンテキストウィンドウ（一度に入れられる入力と出力の全長さ）を1つで分け合う形に変わったので、長い文書を丸ごと入れる作業で差が大きく開いた。

**総合知能**はxhighで50から55に上がった。Claude Opus 5.5（55）と同じ点数で、Claude Sonnet 5.5（52）とGPT-6.1 Terra（47）を上回る。Artificial AnalysisはGPT-6.2 Sol（max 54）より1点上と書いた。

**業務自動化と知識作業**では差がさらに開いた。ZapierのAutomationBench v1.5（Pass^5）は44.0%から52.0%へ8%p上がり、GPT-6.1 Terra（24.0%）とClaude Sonnet 5.5（35.0%）の2倍前後だ。Agents' Last Exam v1.1は67.3%から74.3%へ、AA-Briefcaseは1,563 Eloから1,753 Eloへ190点上がった。同じ知識作業評価のPresentation Elo（レポートや発表資料の視覚的な完成度を測る点数）は1,884で、GPT-6.3 Astra（1,802）より82点上の1位だ。Hydrogen比ではpresentation項目が262点、analytical項目が239点上がった。

**科学・推論**もHLE-Diamondが58.8%から64.7%へ、Terminal-Bench Scienceが52.9%から61.0%へ上がった。**コーディング**はSWE-sweep（リポジトリ全体からバグを見つけて直す評価）でmini-SWEハーネス5.3%→9.1%、Antigravity CLIハーネス13.5%→18.9%だ。ArenaのCode Arena WebDev順位は1,699から1,755へ56点上がり、上位10モデルの中で最も速いモデルになった。セキュアなコードを最初から安全に書くかを見るTrustyWebBench v1.8は1.5%から7.5%へ5倍になった。Google内部のライブコーディングテストでは、頼んでいないコード変更を半分以上、根拠のない主張をほぼ半分に減らし、開発者が修正をキャンセルしたり戻したりする割合も40%減った。

### 変わらないか、むしろ悪くなった領域

すべての指標が右上がりだったわけではない。**マルチモーダル**はMKA 53.4%→53.8%、Video-MME-v2 64.1%→64.6%で0.5%p以内の変化、実質そのままだ。**ターミナル作業**もTerminal-Bench 4.1がモデルカード基準で59.7%→60.0%と変わらず、Claude Sonnet 5.5（63.9%）より低い。Artificial Analysisの別ハーネス測定（55%→62%）では上がったが、モデルカードだけを見ると改善はほとんどない。

もっと気になるのは**幻覚率**だ。AA-Omniscienceで正確さは50%から56%へ6%p上がったが、知らないことを作り上げる割合はHydrogen xhighの8%からHelium xhighの18%へ倍以上に跳ねた。思考レベルを下げるとさらにひどくなる。Helium lowは30%、minimalは59%だ。Artificial Analysisは18%が最大努力レベル基準で、Gemini 4のどのモデルより高いと指摘した。ただClaude Opus 5.5（max）50%、GPT-6.2 Sol（max）55%よりは依然としてずっと低い。

## トークンとコストの差をグラフと表で見る

トークンの節約は「同じ知能をより安く」という形で現れる。既定値`high`がHydrogenの最高設定`xhigh`と同じ指数50を出しながら、作業あたりのコストを$3.61から$2.28へ約37%下げ、出力トークンを40%以上節約する。逆に`xhigh`はトークンを節約する設定ではなく、お金と時間を少し余分に出して知能5点を買う設定だ。

出力トークンは入力トークンより5倍高い（$7.50対$1.50）。しかも思考の過程で使うトークン（thinking tokens）も出力側に付いて課金されるので、出力トークンを40%以上減らす設定が請求書にすぐ反映される。

![トークン使用量の削減率と作業あたりのコスト比較グラフ](/assets/img/posts/2026-12-19-gemini-helium-tokens-chart.png)

*左はHydrogen比のトークン削減率、右はArtificial Analysis Intelligence Indexの作業1件あたりのコスト。*


### 実戦で減ったトークンと時間

ベンチマークの外の実際の作業記録も方向は同じだ。ただしこれらの数値はGoogle内部テストと自社プラットフォームの実験なので、外部で同じように再現されると断言するのは難しい。

| テスト | 減った項目 | 数値 |
| --- | --- | --- |
| Google内部ライブコーディング (medium) | コスト | 20〜30%削減 |
| Google内部ライブコーディング (xhigh) | コーディングのターン速度 | 最大2倍 |
| 内部コーディングテスト | 繰り返しのファイル読み込み | 54%減少 |
| 内部コーディングテスト | 修正のキャンセル・戻し | 40%減少 |
| Google Playground 3Dゲーム生成 | 入力トークン / 時間 | 56.7% / 36.1%削減 |
| Parking Bench (3Dパズル5個) | 総トークン / 時間 | 30.2% / 15.9%削減 |
| Arena Agent Arena | 中央所要時間 / コスト | 43% / 17%削減 |
| 処理速度 | 生成速度 | 約251 tokens/sec |

ArenaのAgent Arena IndexではHeliumが1,284でHydrogen（1,265）を上回り、作業あたりの中央所要時間を43%、コストを17%減らして、大きな競合モデルと同程度の性能を約半分のコスト（$1.25対$2.42）で出したとGoogleは述べた。

## 進化するAIをどう効率よく使うか？

### API・AI StudioでモデルIDを変え、リクエストを整える

1. 既存のリクエストでモデル文字列`gemini-4-hydrogen`または`gemini-3.8-flash`を探す
2. モデルIDを`gemini-helium`に変える（Hydrogenと主要なリクエストスキーマが同じで、Gemini APIのGenerateContentとInteractions APIの両方で使える）
3. `max_output_tokens`を低く固定してある場所があれば65,536以上に上げる（Heliumは入力・思考・出力が1,048,576トークンの窓1つを分け合い、Google AI Studioの文書は1リクエストの既定・上限を65,536トークンと案内する。モデルカードは既定の同期出力の上限を最大128K、バックグラウンドの長文デコード時は最大1Mと書く）
4. 64Kを超える長文出力が要るなら、`background: true`と65,536を超える`max_output_tokens`を一緒に設定する（または最新SDKのクライアント継続書きを使う）
5. 既定の思考レベルが`high`に上がった点を反映する（Gemini 3.8 Flashは`medium`が既定だった）
6. 思考レベルを変えるなら、リクエストの`generation_config`の中に`thinking_level`の値として`minimal`、`low`、`medium`、`high`、`xhigh`のどれかを入れる

### 思考レベルをhighから始めて下げていく

1. ほとんどの作業は既定値`high`のままにする（複雑なコーディング、エージェント実行、ツール呼び出し、マルチモーダル知識作業の推奨既定値だ）
2. 速度とトークンを減らしたいなら`medium` → `low` → `minimal`の順に下げて試す（`medium`は対話型コーディング・UIプロトタイピング・遅延に敏感なツール呼び出し、`low`は軽い推論が付く大容量処理、`minimal`はほぼ思考を切る速いチャット・抽出・分類に向く）
3. `high`では品質が足りない難しい多段階コーディング・エージェント問題にだけ`xhigh`を上げる（最も多くのトークンと最も長い遅延を使う）
4. 自分の評価質問セットでレベルごとの結果を比べる（このとき`max_output_tokens`を大きく取り、出力上限で答えが切れないようにする）
5. 品質基準を超える最も低い`thinking_level`を最終値に選ぶ（Google AI Studioの文書が勧める順だ）

### キャッシュとトークン上限を押さえる

1. 入力が4,096トークンを超える繰り返しのリクエストなら、暗黙キャッシュ（implicit caching、最近送った同じ内容をサーバーが覚えて再利用する方式）が既定で働き、キャッシュに当たったトークンを95%割引してくれるか確認する（入力100万トークンあたり$0.075）
2. 古いコードに`cached_content`フィールドや`cachedContents`・`caches.create`の呼び出しが残っていれば外す（Heliumは明示キャッシュに対応しない）
3. 思考トークンと、グラウンディング（検索結果を根拠として付ける機能）用の内部システム指示・関数宣言のトークンまで課金対象に入る点を反映して予算を組む
4. Google検索グラウンディングが要るなら、有料枠で月5,000回無料（すべてのGemini 3以上のモデルが分け合う）、その後1,000回あたり$14、1日1,500回の上限を確認する（無料枠はグラウンディングなし）

### 計画と実行を別のモデルに分ける

1. 計画・設計のターンは`gemini-4-neon`や`gemini-4-carbon`に任せ、実行・編集のターンは`gemini-helium`に渡す
2. 1つの会話セッションで続けるなら`previous_interaction_id`を渡して会話の状態と思考段階を保つ
3. 並列サブエージェント（下位の作業を分けて同時に回す小さなエージェント）の作業では、上位モデルが計画を立て、Heliumが調査・ファイル照会・実装を分けて担う構成にする

Heliumは難しい未解決の問題を最初から設計する用途より、大きなモデルが押さえた計画を素早く実行して検証する側に合う。だからNeonとHeliumを1つのセッションで組んで使う組み合わせが実戦でよく出てくる。

## 適用時の注意点

最初に見るべき数字は幻覚率だ。HeliumはAA-Omniscienceの正確さを50%から56%へ上げたが、同じ評価で知らないことを作り上げる割合がxhigh 18%、low 30%、minimal 59%まで跳ねた。Hydrogen xhighが8%だったので、最高設定でも倍以上に上がったわけだ。

- **思考レベルを下げると幻覚が急増する。** xhigh 18%もClaude Opus 5.5（max）50%やGPT-6.2 Sol（max）55%よりは低いが、Hydrogenよりは確実に後退した。数字・日付・引用が大事な質問は`high`以上にして、`minimal`は抽出・分類・ルーティングにだけ使う。答えの根拠は原文と照らし合わせ、必要なら有料枠の検索グラウンディングで根拠を結びつける。
- **知識の基準日は2026年3月だ。** モデルカードは知識カットオフが2026年3月で、一部の領域はもっと古い可能性があると明かしている。最新のニュース・価格・政策は検索グラウンディングか最新の資料を別に入れる必要がある。
- **`xhigh`を既定のように使わない。** モデルカードは、高い思考レベルでは性能のためにトークンを余分に使うことがあると警告する。同じ作業基準で`high` $2.28・6.4分、`xhigh` $3.80・11.0分なので、コストが67%、時間が73%多くかかる。`high`で足りないときだけ`xhigh`に上げ、段階ごとの評価のあと最も低いレベルを選ぶほうがいい。まれに遅くなったりタイムアウトしたりする問題も、モデルカードが限界として挙げている。
- **無料枠はデータが製品改善に使われる。** AI Studioの料金表は、無料枠の「Used to improve our products」がYes、有料枠はNoと書く。機微な文書は有料枠で扱うほうが安全だ。
- **無料のGeminiアプリはHeliumが自動で付く。** Googleのブログは、無料利用者が自動モデル選択を通じて適した質問でHeliumを使うと説明する。いつもHeliumが答えると決めつけず、モデル表示を確認したほうがいい。
- **入力は複数の形、出力は文字だ。** Artificial Analysisは、Heliumが文章・画像・動画・音声の入力を受け、テキストだけを出力すると書いた。絵や表が結果に要るなら、画像生成モデルやツールを別に付ける必要がある。
- **互換性の問題が残っている。** 以前のHydrogenや3.8 Flashのコードでサンプリング設定と明示キャッシュをそのままにすると、値が無視されるか`400`エラーが出る。具体的な項目は下のQ&Aの最初の質問にまとめた。

## Q&A

<style>
  .qa-box {
    margin: 1.5rem 0 2rem;
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }
  .qa-item {
    border: 1px solid var(--border-color, #e5e7eb);
    border-radius: 10px;
    background: var(--card-bg, rgba(128, 128, 128, 0.04));
    overflow: hidden;
    transition: border-color 0.2s ease, box-shadow 0.2s ease;
  }
  .qa-item[open] {
    border-color: var(--link-color, #2a7ae2);
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  }
  .qa-q {
    list-style: none;
    cursor: pointer;
    padding: 1rem 1.15rem;
    display: flex;
    align-items: center;
    gap: 0.7rem;
    font-weight: 600;
    color: var(--heading-color, inherit);
    line-height: 1.45;
  }
  .qa-q::-webkit-details-marker {
    display: none;
  }
  .qa-badge {
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 1.55rem;
    height: 1.55rem;
    border-radius: 6px;
    background: var(--link-color, #2a7ae2);
    color: #fff;
    font-size: 0.8rem;
    font-weight: 700;
  }
  .qa-q-text {
    flex: 1;
  }
  .qa-q::after {
    content: "+";
    flex-shrink: 0;
    font-size: 1.15rem;
    font-weight: 500;
    color: var(--text-muted-color, #888);
    transition: transform 0.2s ease;
  }
  .qa-item[open] .qa-q::after {
    content: "−";
  }
  .qa-a {
    padding: 0.9rem 1.15rem 1.1rem 3.4rem;
    border-top: 1px solid var(--border-color, #e5e7eb);
    color: var(--text-color, inherit);
    font-size: 0.96rem;
    line-height: 1.7;
  }
  .qa-a p:last-child {
    margin-bottom: 0;
  }
</style>
<div class="qa-box">
  <details class="qa-item" open>
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">HydrogenからHeliumに移したあと400エラーが出たり、ツール呼び出しが壊れたりするとき、何を消せばいいか</span></summary>
    <div class="qa-a"><p>最もよくある原因は、古いコードに残ったサンプリング設定だ。Heliumはリクエストから<code>temperature</code>、<code>top_p</code>、<code>top_k</code>を外すよう案内する。範囲内の<code>temperature</code>と<code>top_p</code>の値はサーバーが無視するが、範囲を外れると<code>400</code>検証エラーを返し、<code>top_k</code>はInteractions APIで対応していないので値に関係なく<code>400</code>エラーになる。</p><p>明示キャッシュも外す。Heliumは<code>cachedContents</code>と<code>caches.create</code>に対応しないので、リクエストの<code>cached_content</code>フィールドを消す。代わりに4,096トークン以上の入力で暗黙キャッシュが既定で働き、当たった入力トークンは95%割引される。</p><p>ツール呼び出しが<code>MALFORMED_FUNCTION_CALL</code>で壊れるなら、宣言したツールなしにシステム指示で生テキストのJSONツール呼び出しを出力させた場合だ。関数呼び出しツールをネイティブに宣言するか、構造化出力でJSON応答を制限すればいい。会話の状態はステートフルモードで<code>previous_interaction_id</code>によりサーバーが保ち、ステートレスな<code>step_list</code>モードでは返ってきた<code>thought</code>、<code>processing_call</code>、<code>processing_result</code>の段階をすべてのターンにそのまま送り直す必要がある。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">PDFや動画ファイルを入れるとき、トークン処理の既定値はどう変わったか</span></summary>
    <div class="qa-a"><p>動画は、対応するGoogle GenAI SDKバージョンの同期リクエストで動画パートの<code>processing</code>を省くと、既定値が<code>"auto"</code>になる。サーバーは短いクリップを静的（static）に、長い動画はエージェント（agentic）方式にルーティングし、長い録画では最大88%のトークンを節約する。<code>"processing": "static"</code>や<code>"agentic"</code>と直接選ぶこともできる。ただ<code>background: true</code>のリクエストは<code>processing</code>を省くと<code>"static"</code>に落ちるので、バックグラウンドの動画処理には<code>"auto"</code>を明示する必要がある。</p><p>1 FPS固定のサンプリングが要るか、ステートレスな<code>step_list</code>セッションを使うなら<code>"processing": "static"</code>を明示し、ステートレスセッションでは<code>processing_call</code>と<code>processing_result</code>の段階をターンの間で保つ。</p><p>PDFは<code>processing</code>オプションを省くと、埋め込みテキストを別に抽出して送らず、288 DPIでレンダリングしたページ画像（<code>page_image</code>）だけを送る。Geminiはその画像から文字を視覚的に読む。抽出テキストも一緒に送るなら<code>content_layers</code>を<code>["page_image", "page_text"]</code>と設定する。<code>["page_text"]</code>だけ渡すとページ画像が抜け、<code>page_text</code>を明示すると抽出テキストのトークンが課金される。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">HeliumとNeon・Carbon・3.5 Flash-Liteはいつ分けて使い、1つの作業の中で混ぜられるか</span></summary>
    <div class="qa-a"><p>役割分担は明確だ。HeliumはHydrogenを継ぐ大容量・高速モデルで、大容量の処理、並列サブエージェント、コンピュータ操作、コーディング、複雑な日常業務に向く。Googleは、Gemini Neonのような大きなモデルが難しい未解決の問題を計画・調整し、Heliumが並列サブエージェントとして調査・ファイル照会・実装を担う構成を押し出す。</p><p>難しいアーキテクチャ設計、デバッグ、科学、セキュリティ検証はGemini Carbonに任せる。複雑なソフトウェアエンジニアリングと知識作業で最前線の知能と速い端末間の完了が要るならGemini Neonだ。大容量の分類、ルーティング、1秒未満の遅延を目標とする作業は引き続きGemini 3.5 Flash-Liteが担う。</p><p>混ぜて使うこともできる。1つのマルチターンセッションで<code>previous_interaction_id</code>を使い、計画ターンは<code>gemini-4-neon</code>（長期の検証は<code>gemini-4-carbon</code>）、実行ターンは<code>gemini-helium</code>に送る方式だ。Google AI Studioの文書が「Pair models」の節で紹介している組み合わせだ。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">間接プロンプトインジェクション攻撃や生物・サイバーリスクのような安全性はHydrogenより良くなったか</span></summary>
    <div class="qa-a"><p>間接プロンプトインジェクション攻撃は確かに良くなった。Gray Swanの間接インジェクション評価2.0で、15回の注入試行のうち成功率が1.3%と、Hydrogenの3.7%や同じクラスの競合モデルの3.1〜9.0%より低かった。</p><p>生物リスクも同じだ。Gray Swanの生物レッドチーム評価で、成功した生物攻撃をHydrogenより約3分の1に減らし、一方で正常な大学院レベルの科学質問を拒否する割合は3.9%でHydrogen（6.3%）より下がった。不可能な作業に対する制限を迂回しようとする試みは半分に、コーディングの近道を選ぶ割合は1.2%（Hydrogen 3.2%）に減り、多段階エージェント実行1,000回のうち誤った行動は1回未満だった。リアルタイムのモニターが実行前に止めた事例では、Heliumは再試行せず止まった。</p><p>モデルカードのGemini 3.8 Flashとの安全評価では、画像-テキスト安全性が+3.50%p、不要な拒否が−6.00%p（減少）、多言語安全性は−0.40%p、拒否の口調は−2.00%p（悪化）と出た。Frontier Safety評価ではGemini Argon比で一般能力は増えたが、しきい値（MCC）未満だったので全体の核心能力評価は不要だった。ただ生物（CBRN）とサイバーセキュリティの核心能力しきい値（CCL）は、追加の標的評価のあとも排除できなかったとモデルカードは書いている。</p></div>
  </details>
</div>
