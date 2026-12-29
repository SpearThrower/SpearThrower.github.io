---
title: "Claude Quick Writeでどのアプリでも音声入力と下書き作成：Mac・Windows・Linuxの設定と注意点"
date: 2026-12-29 18:10:00 +0900
lang: ja
translation_key: claude-quick-write-guide
permalink: /ja/posts/claude-quick-write-guide/
description: "Mac・Windows・Linuxのどのアプリでも声で書いて直せるClaude Quick Writeの設定方法と限界を公式ドキュメントでまとめた。"
image:
  path: /assets/img/posts/2026-12-29-claude-quick-write-guide-cover.jpg
  alt: ""
toc: true
hidden: true
---

Claude Quick Writeは、カーソルがあるアプリの中でキーを押して話すと、その場に文章を打ち込んでくれる機能だ。2026年12月17日にClaudeデスクトップアプリで[ベータとして始まり](https://claude.com/changelog/dictate-with-quick-write)、macOSとWindows、Linuxで使える。

| 項目 | コピー＆ペースト | Quick Write |
| --- | --- | --- |
| 書き込む場所 | Claudeのチャット画面 | 今カーソルがある場所 |
| 手順 | コピーして貼り付け | キーを押して話す |
| 下書き | チャットで頼む | その場で頼む |
| 文章の修正 | 選んでチャットへ | 選んでその場で頼む |
| 準備 | 不要 | 音声入力をオン |

## 何ができるか

Quick WriteはClaudeデスクトップアプリの中にあるが、文章が入るのは別のアプリだ。メール本文やメッセージの入力欄など文章を入れたい場所をクリックし、キーを押したまま話して指を離すと、話した内容がカーソル位置に入る。

Claudeのウィンドウを開いたり、新しい会話を作ったりする必要はない。今見ている画面の作業を続けたまま、文章だけを声で埋めていく形だ。

キーは三つに分かれている。音声入力は話した内容をそのまま入力し、音声リクエストは声で下書きや修正を頼み、タイプ入力のリクエストは同じ頼みごとを文字で打ち込む。

対応範囲は[Claudeデスクトップアプリ19.28495.0以降](https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop)だ。macOSは14以降、WindowsとLinuxはX11セッションが基準で、Waylandでは動かない。ベータなのでFree・Pro・Max・Ultraプランで使え、Team・Enterpriseにはまだない。会社や学校が管理する端末では管理者が許可するまでオフのままだ。

音声入力のショートカットはmacOSで右Commandキー、WindowsとLinuxで右Ctrlキーだ。Claudeはキーを押している間だけ聞き、指を離した瞬間に入力を終える。

Clean up dictationがオンなら、言い間違いや話している途中の言い直しをClaudeが整える。[公式の記事](https://claude.com/resources/articles/talk-instead-of-type)は「Let's meet at 3, actually, make it 4」と言ったものを「Let's meet at 4」に整える例を挙げている。この機能は最初からオンで、設定で外せる。

入力できる欄がないウィンドウなら、音声入力した文章はクリップボードにコピーされる。音声入力は60言語に対応し英語以外はベータ、音声モードは50言語に対応する。

声で頼む音声リクエストは、macOSで右Commandと右Option、WindowsとLinuxで右Ctrlと右Shiftを同時に押して話す。「木曜日は大丈夫だと伝えて」のように伝えたいことをそのまま話すと、Claudeが返信の下書きを作ったり文章を直したりする。

タイプ入力のリクエストは、macOSの右Optionキー、WindowsとLinuxの右Altキーを押しながら頼みごとを打ち込む。どんな文にするか決まっているときや、声では頼みにくい名前や数字を入れるときに使う。

三つのキーはどれも、文章を入れる場所を先にクリックするところから始まる。文章を選んであれば修正や質問に使え、短い新しい文章はすぐに入力され、長い文章や質問はプレビューや回答カードで先に出る。

[ここに実際に使ってみた2行メモを入れてください]

## 具体的な手順と使い方

設定を一つオンにしてmacOSの権限を許可すれば終わる。オンにしてしまえば、アプリを行き来しながら三つのキーで音声入力と作成の頼みごとをすぐに使える。

### Quick Writeをオンにする

- Claudeデスクトップアプリを最新にする: バージョン19.28495.0以降が必要だ。macOSは14以降、WindowsとLinuxはX11環境で動く。
- 設定画面を開く: ClaudeデスクトップアプリのSettingsからDesktop appに入る。古い設定画面のバージョンなら、SettingsのSystemの下にあるThis computerに同じ項目がある。
- Dictate anywhereをオンにする: Quick writeの下にあるスイッチをオンにする。
- データ送信の案内を読む: 何が送られるか書かれた案内を読み、Got it.を押す。同じスイッチをオフにすればいつでも止まる。
- macOSの権限を許可する: アクセシビリティとマイクの権限を許可する。この二つが塞がっていると、キーを押しても反応しないか音が入ってこない。
- プランと管理端末を確認する: Free・Pro・Max・Ultraプランで使え、Team・Enterpriseにはまだない。管理端末なら管理者に許可を頼む。

### 三つのキーで音声入力と頼みごとをする

- 音声入力で文章を入れる: 文章を入れる欄をクリックし、右Commandか右Ctrlキーを押したまま話す。話し終えたらキーから指を離す。
- 言い間違いの整理に任せる: Clean up dictationがオンなら「3時に会おう、いや4時に」のように言い直しても、最後の意図どおりに整う。
- 整える前の原文をもらう: Claudeが文章を整えている途中にEscを押すと、整える前の原文がそのまま入力される。
- 音声リクエストで下書きをもらう: 右Commandと右Option、または右Ctrlと右Shiftを同時に押して伝えたいことを話す。「木曜日は大丈夫だと伝えて、2時も可能か聞いて」のように話すと返信の下書きが出る。
- タイプ入力のリクエストで正確に頼む: 右Optionか右Altキーを押したまま頼みごとを打ち込む。静かな場所で働くときや、正確な名前と数値を入れたいときに使う。
- プレビューを見る: 短い新しい文章は普通すぐに入力される。長い文章と質問はプレビューや回答カードで先に出るので、内容を見てから入れる。
- 選んだ文章を直す: 変えたい文章をドラッグして選んでから頼むと、Claudeが整えたり質問に答えたりする。短くしてほしい、柔らかくしてほしいと頼める。
- 2分の上限を覚えておく: 音声入力は2分たつと自分で終わる。長いメールは段落ごとに分けて話す。

### 設定を整える

- キーを変える・オフにする: Settings > Desktop app > Quick writeでショートカットを変えたりOffにしたりする。
- Clean up dictationを調整する: 整った文章がよければオンにし、話したとおりに残したいならオフにする。
- Words to recognizeを埋める: よく使う名前や製品名を最大30個まで入れる。キーを押した瞬間にこのリストが送られ、認識の精度が上がる。
- モデルを選ぶ: 頼みごとを処理するモデルを同じ画面で選ぶ。
- 入力禁止アプリを決める: never-type listにClaudeに文章を入れてほしくないアプリを書く。パスワード管理アプリや金融アプリのように、誤って触ると困る場所を入れるといい。

## 使うときに気をつけること

Quick Writeはほとんどのアプリに文章を入れられるが、入れられない場所がはっきりある。飾りが付いた文章を直すと飾りが消える点にも気をつける。データが送られるタイミングにも0.7秒という基準がある。

- **動かない場所**

  ターミナル、パスワード管理アプリ、安全な入力欄、never-type listに入れたアプリ、文章を書けない場所では動かない。コードエディタで複数行を入れようとすると、入力の代わりにCopyボタンが出る。

  Claudeデスクトップアプリの中では、プレビューと埋め込みページで動かない。アーティファクトとシークレットチャットでは音声入力だけができる。

  Google Docsでは、直したい文章をタイプ入力の欄に自分で貼り付ける必要がある。音声入力で段落を上書きする形は通らない。

- **飾りがプレーンテキストになる**

  選んだ文章を置き換えるとき、結果はプレーンテキストで入る。リンクや太字などの飾りは消えるので、飾りが大事な文書を直すときは元を別に残しておく。

  短い返信を整えるなら問題にならないが、報告書や表のように見た目が入った文書なら、変える前にコピーをもう一つ作っておくと安全だ。

- **0.7秒後に音声が送られる**

  キーを押すとWords to recognizeが最大30個まですぐに送られ、0.7秒たつと音声が送られ始める。音声には近くで話している人の声も一緒に入る。

  音声そのものは保存されず、音声入力の原文もClaudeが整えたり後続の作業を頼んだりしなければ保存されない。ただしリクエストと整えられた音声入力はチャット履歴には残らず、利用量の上限には数えられる。

- **ウィンドウの文字は許可を得てから読む**

  Quick Writeはスクリーンショットを撮らない。何も選んでいないとき、Claudeはウィンドウの文字を読んでいいか先に聞き、Alwaysを選ぶとそのアプリのすべてのウィンドウか、そのサイトのすべてのページに適用される。

  パスワード欄、パスワード管理アプリが隠したと示したクリップボードの項目、ブラウザのシークレットウィンドウは読まないように設計されている。macOSとWindowsではブラウザで開いたclaude.aiとclaude.comのページを読まない。ただしそこから自分で選んだテキストはリクエストと一緒に送られる。

  ウィンドウには他の人が送ったメッセージのように別の人の文章が混ざることがあり、その文字がClaudeを思わぬ方向へ導くことがある。結果がおかしいときはそのウィンドウを読まないと答えたり、never-type listにアプリを入れたりする。

- **モデルの学習には使わない**

  Quick Writeのリクエストと音声入力は、設定に関係なくモデルの学習には使わない。安全の審査に引っかかった内容だけが例外で、そのときはプライバシーセンターに書かれたとおりに扱われる。

  ただし一覧から消しても、リクエスト全体や整えられた音声入力の記録が一定期間別に残る。貼り付けた内容と許可したウィンドウの文字もそこに入り、取り消したリクエストも保存されることがある。

- **プラットフォームの限界**

  LinuxのWaylandには対応していないのでX11セッションで使う。macOSは14以降が必要だ。管理端末では管理者がオンにするまでQuick Writeはオフのままだ。

  音声入力の60言語と音声モードの50言語のうち、英語以外はベータなので認識が揺れることがある。大事な文はプレビューを確かめてから入れる。

## Q&A

本文で扱っていない例外とトラブル対処だけを集めた。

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">キーを押して話したのに何も起きない</span></summary>
    <div class="qa-a"><p>他のキーを一緒に押さず、普段より少し長く押してみる。そのうえでDictate anywhereがオンか、ショートカットがOffになっていないか、Claudeにマイクの権限があるか、オンラインにつながっているかを順に確かめる。</p><p>SettingsにQuick writeの項目すら見えないときは、プランが対応範囲か、Claudeデスクトップアプリが19.28495.0以降か、管理端末のポリシーが止めていないかを見る。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Quick EntryとQuick Writeは何が違い、いつどちらを使うか</span></summary>
    <div class="qa-a"><p>Quick EntryはMac専用で、すべてのプランで使える。Optionキーを二回押してどこからでも小さな入力欄を開き、新しいチャットを始める。スクリーンショットとアプリウィンドウの共有、Caps Lockでの音声入力も一緒に使える。画面の中身を文脈にしてClaudeに聞きたいときに選ぶ。</p><p>Quick Writeはチャットを開かず、今使っているアプリのカーソル位置に文章を入れる。macOSとWindows、Linux X11でFreeからUltraまでのプランに開いていて、TeamとEnterpriseにはない。メールやメッセージの入力欄に文章をそのまま入れたいときに選ぶ。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">保存された音声入力とリクエストはどこで見て、消したり書き出したりできるか</span></summary>
    <div class="qa-a"><p>Settings &gt; Privacy &gt; Your data &gt; Quick write &gt; Manageで一覧を見て項目を消す。一覧にはリクエストや整えられた音声入力、原文、応答、日付、アプリの種類、結果の種類が残り、クリップボードの内容や画像、ウィンドウの文字は保存しない。</p><p>Settings &gt; PrivacyのExport dataでコピーを受け取る。書き出しには一覧にあるリクエストと整えられた音声入力、原文、応答、日付、アプリの種類、結果の種類が入る。応答したモデル、クリップボードの内容、ウィンドウの文字、Words to recognize、アカウントの指示は入らない。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">1台のパソコンのClaudeアカウント二つがQuick Writeの設定を共有するのはなぜか</span></summary>
    <div class="qa-a"><p>Quick Writeの設定とウィンドウを読む許可、Words to recognizeはパソコンに保存され、同じパソコンのユーザーの中にあるClaudeアカウントがこの設定を一緒に使う。そのため別のアカウントでログインしてもショートカットと入力禁止アプリの一覧が一緒に変わる。</p><p>アカウントごとにショートカットとnever-type listを分けたいなら、パソコンのユーザーアカウントを分けてログインする。</p></div>
  </details>
</div>
