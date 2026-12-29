---
title: "ExcelでPythonとCopilotを使う方法：対応端末の限界と=PY・xl()数式のワークフロー"
date: 2026-12-18 18:00:00 +0900
lang: ja
translation_key: python-in-excel-copilot
permalink: /ja/posts/python-in-excel-copilot/
description: "Excelで=PY数式とCopilotの高度な分析を使ってPython分析を回し、Power Queryで外部データを渡す手順と端末ごとの限界をまとめた。"
image:
  path: /assets/img/posts/2026-12-18-python-in-excel-copilot-cover.jpg
  alt: "スプレッドシートの格子と棒グラフ、点線のコンテナの中のクラウドがつながっている様子を描いたエディトリアルイラスト"
toc: true
hidden: true
---

ExcelでPythonの分析を回すのに、PCへPythonをインストールする必要はない。セルに`=PY`と入力するかCopilotのチャット画面に質問を投げると、計算はMicrosoftクラウドの隔離されたコンテナで動き、結果だけがシートに入力される。ただしこの構造のせいで、インターネット接続が切れると数式は止まり、iPhone・iPad・Android版のExcelではPython数式がエラーになることがある。この記事では公式文書に書かれた対応範囲と限界から押さえ、実際にたどれる実行手順をまとめてみた。

| 区分 | 従来のExcel手作業 | ExcelのCopilot・Python |
| --- | --- | --- |
| 繰り返し集計 | 関数のコピー・貼り付け | `=PY`の1セル |
| 複雑な統計 | アドイン・手計算 | 組み込みの分析ライブラリ |
| グラフ制作 | 書式を一つずつ調整 | コードで再現 |
| データ探索 | 直接フィルタリング | 自然言語の質問 |
| 外部データ | 直接インポート | Power Query連携 |
| モバイル作業 | そのまま可能 | 編集不可 |

## 何ができるか

Excelシートの中でPythonのデータ分析ツールをそのまま使え、コードを知らなくてもCopilotに質問して同じPython分析をさせられる。重い統計と繰り返しのデータ整理を、別のプログラムなしで1つのブック（1つのExcelファイル）の中で終えるのが核心だ。

Python in Excelにはライブラリが標準で入っている。名前を挙げると、pandas（表形式データを扱う道具）、NumPy（数値配列の計算）、Matplotlib・seaborn（グラフ）、statsmodels（統計モデル）の5つが最初からロードされる。ここにscikit-learn（機械学習）、SciPy（科学計算）、beautifulsoup4（ウェブ文書のパース）、wordcloudといったライブラリを必要に応じて読み込んで使える。だから「複数のシートを合わせて地域ごとの中央値を出し」「売上の推移から外れ値を見つけ」「顧客を似た消費傾向ごとにまとめる」といった作業まで、1つのセルで処理できる。

結果は2つの形で返ってくる。1つはExcelの値で、もう1つはPythonオブジェクト（計算結果をPythonの形のまま持っている値で、セルにカードのアイコンが付く）だ。表形式の結果を入れるDataFrame（pandasの表データオブジェクト）をPythonオブジェクトとして残しておけば、次のPython計算でそのまま続けて使えて便利だ。逆に結果を普通の数値・文字列としてシートに展開すれば、Excelの条件付き書式や関数、グラフをその上にすぐ載せられる。Matplotlibで描いたグラフは画像で戻り、シートに絵のように貼り付く。もちろん計算が自分のPCではなくクラウドで動くぶん、オフラインでは何も動かない。

## 具体的な実行方法と手順

手順は思ったより短い。対応するMicrosoft 365のサブスクリプションと最新のExcelを用意し、シートにデータを上げてから`=PY`セルかCopilotで分析を回せばいい。ただ外部ファイルは必ずPower Query（Excelに入っているデータのインポート・変換ツール）を通す必要があるので、その通路は最初から開けておいたほうがいい。

### 準備する：サブスク・更新・インターネット接続の確認

最初に詰まるのがここだ。Python in Excelは有料のMicrosoft 365サブスクリプション（コンシューマー・商用・教育用）でしか動かず、無料のコンシューマーアカウントや、一度買って使い続ける永続（単体）ライセンス、端末単位で付くデバイスベースのライセンス、複数の利用者が同じコンピュータを共有する共有コンピュータのライセンス有効化（SCA）環境には対応しない。ここに当てはまるなら、機能そのものが開かない。

1. 自分のサブスクが対象か確かめる（企業・ビジネスはWindows Current Channel 2408以上、Mac 16.96以上とWeb版Excelで対応し、ファミリー・個人サブスクはWebとWindows Current Channel 2405以上でプレビューとして提供される）
2. Excelの更新チャネルをCurrent Channelに合わせ、最新ビルドに更新する
3. インターネットにつながっているか確認する（計算がMicrosoftクラウドで動くので、接続がないと数式は実行されない）
4. Microsoft 365の接続された環境（クラウド計算のようにインターネットでMicrosoftのサーバーとやり取りする機能）がオンか確認する
5. 新しい空白のブックで`数式`タブを開き`Pythonの挿入`を押すか、セルに`=PY`と入力してオートコンプリートの一覧から`PY`を選ぶ

`=PY`と入力したあと下矢印キーとTabでオートコンプリートの項目を選ぶか、開き括弧を付けて`=PY(`まで打つと、セルがPythonエディタに変わる。その状態でセルにPythonコードをそのまま書けばいい。このときセルにはPYのアイコンが付き、数式バーにも同じアイコンが表示される。

### セル範囲を参照し、戻り値の形を選ぶ

Pythonコードの中でExcelのデータを呼ぶ通路は`xl()`関数の1つだけだ。範囲、名前、テーブル、画像、Power Queryの接続をすべて参照でき、最初の行が見出しかどうか教える`headers`引数を任意で付けられる。たとえば`xl("A1:Z10", headers=True)`と書けば、A1:Z1を見出しとして残りの列を表データとして取り込む。テーブルなら`xl("MyTable[#All]", headers=True)`のようにテーブル名と全体範囲の指定子を一緒に使うのが安全だ。

1. Pythonセルを編集モードにして、参照するセルや範囲をマウスで選ぶ（選んだ範囲のアドレスがセルに自動で入る）
2. 必要なら`F2`キーで編集モードと入力モードを行き来しながらアドレスを直接直す
3. 数式バーのPython出力メニューか、セルの右クリックメニューの`Python出力`で戻り値の型を選ぶ（0ならExcelの値、1ならPythonオブジェクト）
4. DataFrameの結果をシートに展開したいなら、セルの横の`データの挿入`アイコンを押して`arrayPreview`のような値を選ぶ
5. コードが長くなるなら数式バーを広げる（Ctrl+Shift+U）か、`Python in Excel コード エディター`で色の強調とオートコンプリートをオンにする

Pythonオブジェクトで返ってきた結果は、カードのアイコンを押してプレビューを開けるので、大きな表を扱うときにどんな形か確かめられて便利だ。一方、Excelの値で返ってくれば結果がセルにそのまま展開されるので、条件付き書式や普通のExcel関数をすぐ当てられる。ただこのとき値が複数のセルにあふれ、下のマスにすでに中身があると`#SPILL!`エラーになるので、結果を展開する場所は空けておいたほうがいい。

### 外部データはPower Queryで先に取り込む

Pythonコードで`pandas.read_csv()`や`pandas.read_excel()`を使いたくても、このコンテナでは実行されない。コンテナがネットワークや外部APIの呼び出し、ローカルファイルへのアクセスを完全に遮断しているので、そうした関数を呼ぶとすぐに`#PYTHON!`エラーが出る。外部データはExcelの`データ`タブにあるインポートと変換（Power Query）で先につないでおき、Pythonではその接続名を`xl()`で呼ぶのが定石だ。

1. `データ`タブで`データのインポート`を押し、CSV・データベース・Webサービスなど元のデータを選ぶ
2. プレビュー画面でテーブルを選び、`読み込み`の横の矢印を押して`Load To...`へ入り、`接続のみ作成`を選ぶ（シートに表を展開しなくてもPythonで使える）
3. `クエリと接続`画面にできたクエリ名を確認する
4. Pythonセルに`xl("クエリ名")`と入力してDataFrameとして受け取る
5. `データの挿入`アイコンで`arrayPreview`を押し、加工した結果をシートに展開する

ここで一点引っかかる。外部データをPower Queryで取り込んでPythonに渡すこの道は、Web版Excelでは対応していない。Webで作業しているなら、デスクトップのExcelでクエリを作っておくか、すでにシートに上がっている表を`xl()`で参照する方向に切り替える必要がある。

### Copilotに質問してPython分析を回す

ExcelのCopilotは、質問を解釈するときにもPythonベースの分析を使う。ブックの中で表のようなデータを見つけて計算し、直接の答えと必要ならコードブロックまで示す。ただし構造化されていないデータには対応しない。

1. ExcelでCopilotのアイコンを押してチャット画面を開く
2. 質問するデータのある表を選ぶか、範囲の中にカーソルを置く
3. チャット画面に自然言語で質問を入力して回答を確認する（答えと一緒にコードブロックを開いてどんな計算をしたか見て、必要ならコードの要約を頼んで論理を検証できる）
4. 回答の下の後続の質問で続ける
5. 結果が気に入らなければ、回答の下の後続の提案`Get deeper results using advanced analysis mode`を押すか、チャットに`Enter advanced analysis mode`と入力する
6. 新しいシートにできたPythonセルを直接直し、必要に応じて再計算する（終えるなら`Stop advanced analysis`を選ぶ）

普通のチャットの回答に出る表やグラフはシートに静的に差し込むだけなので、あとで自動的に更新されない。一方、高度な分析モードは新しいシートに編集可能なPythonセルを作ってくれるので、元のデータが変わっても同じコードを回し直して最新の結果を得られる。ここで必ず覚えておきたい条件が1つあり、Copilotの編集機能は計算オプションが`自動`に設定されているときだけ動く。

## 適用時の注意点

最初にぶつかる壁は端末と環境で、次がクラウドコンテナの遮断壁だ。対応していない端末でPython数式の入ったファイルを開くと、ブック自体は見られるが、Pythonセルを再計算した瞬間にエラーが表示される。iPad・iPhone・Android版のExcelは公式に非対応の一覧に載っているので、移動中は読むだけにして、編集はデスクトップかWebでするのが安全だ。

数式の文法にもなかなかの制約がある。`=PY`関数は数式バーから直接入力したり見たりできず、Pythonエディタが代わりに作ってセルに入れる。他のExcel関数と一緒に使えないので、`IF`や`SUM`の中にPython数式を入れ子にするような組み合わせはそもそも入力できない。関数の引数であるPythonコードと戻り値の型も、必ず決まった値でなければならない。代わりに`FORMULATEXT`関数でセルに入っているPython数式を読み取って確認でき、アドインはこの関数を読んだり書いたりできる。

よく出会うエラーもまとめておく。計算がクラウドで動くので結果が遅れて届くと`#BUSY!`が出て、60秒を超えると`数式`タブの`Pythonグループ`で`ランタイムの初期化`を押すか、Ctrl+Alt+Shift+F9で接続をつなぎ直す必要がある。`#CONNECT!`も同じ方法で解ける。実行時間が足りず`#TIMEOUT!`が出たら、`ファイル > オプション > 詳細設定`のこのブックを計算するときの項目でPython数式の制限時間を伸ばせる。`RAND`関数のように値がしょっちゅう変わるセルをPython数式が参照すると`#CALC!`が出て、一度に扱えるデータが100MBを超えても同じエラーになる。`#PYTHON!`は文法エラーの可能性が大きく、自動で開く診断画面で標準出力とエラーメッセージを見れば原因がすぐ分かる。

セキュリティ面で知っておきたいのは、データがクラウドに保存されないことだ。コンテナはブックが開いている間か、制限時間に達するまで保たれ、使い終われば破棄されて、セッションとユーザーの間にデータは残らない。Pythonコードは自分のコンピュータやアカウントにアクセスできず、ネットワークやユーザートークンにも触れない。データは第三者と共有されず、CopilotのAI学習にも使われない。ただCopilotが作った回答とコードは間違うことがあるので、数字をそのまま信じる前に計算過程を検討する習慣が要り、Copilotがブックを直接直す場合は共同編集している人にも保存済みの変更がそのまま見えるので、バージョン履歴で戻せることを覚えておくといい。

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">スタンダード計算とプレミアム計算は何が違って、手動・部分再計算モードはなぜ選べないのですか？</span></summary>
    <div class="qa-a"><p>有料のMicrosoft 365購読者は基本、スタンダード計算と自動再計算だけを使え、毎月決まった上限まではより速いプレミアム計算も一緒に提供される。この上限を使い切るとその月の残りはスタンダードに下がり、翌月の初めにまたリセットされる。計算が遅くなったなら、<code>Limit Exceeded: You're using standard Python in Excel calculation speeds.</code> のような案内が出ていないか先に確認すればいい。</p><p>手動・部分再計算まで使うには、Python in Excelアドオンのライセンスが別に要る。アドオンがないのに手動や部分モードを選ぶと、<code>#BLOCKED!</code>と一緒に計算モードが対応していない旨の案内が出る。アドオンを買って複数のコンピュータで使っている途中なら、ライセンスが反映されるまで24〜72時間かかることがあり、そのときは<code>ファイル &gt; アカウント &gt; ライセンスの更新</code>を押して自分で更新する。</p><p>手動・部分モードでは自動再計算が止まって開発中の速度は良くなるが、代わりに値が古いセルは取り消し線で表示される。このときはF9キー、<code>数式 &gt; 今すぐ計算</code>、または古いセルの横のエラーアイコンの<code>Calculate Now</code>のどれかで自分で再計算しないと数字が合わない。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">インターネットからダウンロードしたファイルでPython数式が実行されない、または#BLOCKED!が出るときはどうすればいいですか？</span></summary>
    <div class="qa-a"><p>インターネットや信頼できない出所から入手したブックは、Excelの他のファイルと同じセキュリティポリシーに従う。保護されたビュー（Protected View、ファイルを開くときに編集を止めておく安全画面）ではPython数式は実行されず、Microsoft Defender Application Guardで開いたブックでも既定では動かない。まずファイルを信頼できる場所に移し、編集を許可してから開き直す必要がある。</p><p><code>#BLOCKED!</code>は原因がいくつかに分かれる。Microsoft 365の接続された環境がオフならプライバシー設定で許可する必要があり、ライセンスやバージョンの条件を満たしていない、対応していないアカウントの種類でログインしているときも同じエラーになる。計算資源が再利用されたり接続の上限を超えたりしたときは<code>数式 &gt; ランタイムの初期化</code>で解き、<code>Python functions disabled</code>と出たらリボンの<code>コンテンツの有効化</code>を押すか管理者に頼む。</p><p>セキュリティ警告そのものをポリシーで変えるには、管理者権限のコマンドプロンプトで<code>HKCU\software\policies\microsoft\office\16.0\excel\security</code>の下の<code>PythonFunctionWarnings</code>の値を調整する。値0はすべてのセキュリティ警告を切る既定値、1はPython数式の入ったファイルを開くときに警告バーを出す設定、2はそのブックのPython関数をすべて止めて<code>#BLOCKED!</code>で返す設定だ。たとえば<code>reg add HKCU\software\policies\microsoft\office\16.0\excel\security /v PythonFunctionWarnings /t REG_DWORD /d 1 /f</code>のように実行する。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">複数のシートにPythonセルを散らしたら変数が見つからないのですが、計算順序と初期設定はどうすればいいですか？</span></summary>
    <div class="qa-a"><p>Python in Excelはシートで行優先の順に計算する。1つの行をA列からXFD列まで左から右へなめ、それから次の行へ下りる方式だ。この順序はシートをまたいでもブック内のシート順をそのままたどるので、分析に使うデータと変数を入れたシートが、それを計算するシートより前にないといけない。変数を定義するセルが参照するセルより後ろにあると、名前が見つからずエラーになる。</p><p>だから公式文書は、import文と各種の設定をブックの最初のワークシートにまとめて入れろと勧める。最初のシートを初期化専用に空けておいてもいい。ライブラリの読み込みはセルに直接書くほか、<code>数式 &gt; 初期化</code>で開く作業ウィンドウからも管理でき、このウィンドウはローカルのPythonプロジェクトの<code>init.py</code>に近い役割で、ブックごとに別に適用される。</p><p>このウィンドウにはNumPy・pandas・Matplotlib・statsmodels・seabornを読み込む文と一緒に、<code>import excel</code>、<code>import warnings</code>、<code>warnings.simplefilter('ignore')</code>、<code>excel.set_xl_scalar_conversion(...)</code>、<code>excel.set_xl_array_conversion(...)</code>が既定で入っている。前のライブラリの文は直したり消したりしてもいいが、後ろの5つの文は消すと計算が狂うことがあるので、そのままにしておくのが安全だ。初期設定を変えるとExcelのCopilotのPython分析にも同じように影響する、という点も覚えておく。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">既存のVBAマクロやピボットテーブルをPython数式で置き換えたり、一緒に使ったりできますか？</span></summary>
    <div class="qa-a"><p>結論から言うと、置き換えはできず共存だけできる。Python関数はマクロやVBAコード、他の数式のようなオブジェクトを返せず、Pythonコードはブック内の数式・グラフ・ピボットテーブル・マクロ・VBAの属性にアクセスできない。読み書きできるのは<code>xl()</code>で指定したセルの値と、Power Queryの接続を通して入ってきたデータだけだ。ボタンを押すとレポートを自動で作りファイルを保存する、といったマクロの自動化はそのままVBAに残すべきだ。</p><p>ピボットテーブルも同じで、Pythonセルが直接作ったりフィールドを変えたりはできない。ただPythonの結果をExcelの値として返してシートに展開すれば、その範囲をピボットテーブルやExcelグラフの元データにするのは可能だ。逆に、すでに作ってあるピボットテーブルの結果セルを範囲に指定して<code>xl()</code>で読み込む組み合わせもできる。つまり集計・分析の計算はPythonセルが担い、自動化のトリガーとレポートの枠はVBAとピボットが担う、という役割分担が現実的だ。</p></div>
  </details>
</div>
