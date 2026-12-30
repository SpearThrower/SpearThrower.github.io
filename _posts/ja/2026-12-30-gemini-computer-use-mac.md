---
title: "MacでGeminiのComputer useを無料で使う方法：設定・許可とブロックのアプリ・安全上の限界"
date: 2026-12-30 18:10:00 +0900
lang: ja
translation_key: gemini-computer-use-mac
permalink: /ja/posts/gemini-computer-use-mac/
description: "Apple SiliconのMacでGeminiのComputer useを無料で使うための設定、許可・ブロックするアプリの決め方、任せる前に知っておくべきリスクを公式文書でまとめた。"
image:
  path: /assets/img/posts/2026-12-30-gemini-computer-use-mac-cover.jpg
  alt: ""
toc: true
hidden: true
---

GeminiのComputer useは、自分がほかのアプリを使っている間に、別に用意された仮想画面でクリックや入力、スクロール、メニューの移動を代わりにやってくれる機能だ。

2026年12月15日から、米国・インド・日本・韓国の18歳以上の個人Googleアカウントなら英語で無料で使え、公式ヘルプにはオーストラリアとカナダも対応国として載っている。

チャット欄で答えだけ返すbotとは違い、実際のアプリとファイルに手を触れる。だから設定で大事なのはどのアプリを開かせるかを決め、いつでも止められる手段を残しておくことだ。

| 項目 | 自分でやる | Computer use |
| --- | --- | --- |
| 作業する場所 | アプリごとに自分 | 仮想画面 |
| 繰り返し作業 | 手でクリック | 一度に指示 |
| 見守る | すべて自分で見る | ライブプレビュー |
| 止める | 手を止める | タスク停止ボタン |
| 届く範囲 | 自分で決める | 許可アプリ一覧 |

## 何ができるか

Computer useは、書いた依頼をMacの中の実際のクリックと入力に変えてくれる。MacのGeminiアプリを開き、チャット欄の下にあるTaskを押して`@Computer use`とメンションし、やることを書くと、Geminiは専用の仮想画面で作業を進める。

自分の画面とカーソルは空いたままなので、その間ほかの作業を続けられる。

許可したアプリの中ではクリック、入力、スクロール、メニュー操作ができ、ウェブサイトを代わりに見て回ることもできる。あるアプリで読んだ内容を別のアプリの作業に使うことも可能だ。

Googleが公式に挙げている例は、Downloadsフォルダのレシートから金額と日付を抜き出し、経費報告書のフォームに埋める仕事だ。旅行写真のフォルダをLightroomに読み込み、照明フィルターをかけて背景の雑物を消し、4KのPNGファイルとして書き出す例もある。

ブラウザを開いて季節に合う背景画像を探し、デスクトップの背景に設定する仕事も任せられる。

Macに最初から入っているアプリは、名前を直接挙げて頼む。`@Apple Messages`のあとにやることを書けばメッセージアプリにつながり、Apple Calendarのような標準アプリも同じやり方だ。

作業中はチャットにライブプレビューが出て、Full screenを押せば大きく見られる。Stop taskを押せばいつでも一度で止まる。

条件はいくつかに絞られている。18歳以上で、個人のGoogleアカウントでログインし、MacのGeminiアプリを英語で使う必要がある。

対応国はオーストラリア、カナダ、インド、日本、韓国、米国だ。仕事用や学校のアカウントは、Geminiアプリ自体は開けてもこの機能はまだ使えない。

MacはmacOS Sequoia 15.0以降、Apple Silicon、RAM 8GB以上、空き容量200MB以上が必要で、インターネットも安定してつながっていなければならない。

アプリはgemini.google/macから入手し、リリースノートにはgemini.google/desktopの住所も載っている。更新は上部メニューのGeminiからCheck for Updatesを押し、Install updateで合わせる。

Option + SpaceでGeminiのチャット画面がすぐ開き、ショートカットは設定で変えられる。

[ここに実際に試した2行メモを入れてください]

## 具体的な実行方法と手順

準備は、アプリのインストール、Computer useのスイッチ、macOSの2つの権限、アプリ一覧を決めることの4つに分かれる。最初からたくさんのアプリを許可せず、1つか2つだけ開いてGeminiの動き方を見ながら増やすほうが安全だ。

### Computer useをオンにする

- Macアプリをインストールする：gemini.google/macから受け取った.dmgを開き、GeminiのアイコンをApplicationsフォルダへ移して起動し、ログインする。macOS Sequoia 15.0以降、Apple Silicon、RAM 8GB以上、空き容量200MB以上を先に確かめる。
- アプリを最新にする：Geminiを開き、上部メニューのGeminiからCheck for Updatesを押し、更新があればInstall updateを押す。古いままだと一部の機能が動かなくなる。
- Computer useの設定を開く：画面上部のGemini Settingsを押すか⌘ + ,を押し、左メニューからComputer useへ入る。
- Allow Gemini to work with your Macをオンにする：このスイッチがMac操作の大元の許可だ。
- macOSの権限を2つ許す：AccessibilityとScreen & System Audio Recordingをオンにする。どちらかが抜けるとクリックや画面の読み取りが止まる。
- ファイルのバックアップをオンにする：Use on-demand file backupsをオンにしておくと、Geminiがファイルを変える前に一時コピーを作る。コピーは24時間、または次のプロンプトまで残る。
- ブロックするアプリを登録する：Blocked appsでAdd appを押し、Geminiに絶対に開かせたくない、使わせたくないアプリを選ぶ。パスワード管理アプリと金融アプリを先に入れるとよい。
- 許可するアプリを登録する：Allowed appsでAdd appを押すと、チャットで再度聞かずにそのアプリを開く。一覧から外すときはアプリの上にカーソルを置いてRemoveを押す。

### タスクを任せる

- Taskを開く：チャット欄の下のTaskを押す。質問だけする通常のチャットと違い、実際の操作を任せる場所だ。
- @Computer useとメンションして指示する：どのアプリでどのファイルを開き、どこに結果を入れるかを分けて書く。手順が具体的なほど、見当違いの場所を押すことが減る。
- 最初の許可の問いに答える：Geminiがあるアプリを初めて使うとき、Don't allow、Allow once、Always allowのどれかを聞く。Always allowを選ぶとそのアプリが設定のAllowed appsに入る。Don't allowとAllow onceはその手順かチャットにだけ効き、設定はそのまま残る。
- プレビューで見守る：作業中のアプリ画面がチャットにリアルタイムで出る。Full screenを押せば大きく見られる。
- 標準アプリを直接使う：Apple MessagesやApple Calendarのような標準アプリは、そのアプリをメンションして頼む。`@Apple Messages`のあとにやることを書く形だ。
- 途中で止める：結果がおかしければStop taskを押す。一度押せばすぐ終わる。

### バックアップを確かめ、一覧を戻す

- View backupsを開く：確認したいチャットを選び、View backupsを開くとGeminiが作った一時コピーが見える。
- バックアップの限界を知る：コピーは24時間か次のプロンプトまで残り、アプリの設定と権限によってはまったくバックアップできないアプリもある。
- 許可一覧を整理する：チャットのAlways allowで入ったアプリは、Allowed appsからRemoveで外して次はまた聞かせる。

## 使うときの注意点

Computer useはウェブサイトだけでなく、Macのログイン済みアカウントとファイルに直接触れ、画面に出ている見知らぬ文章がGeminiを思わぬ方向へ導くこともある。Googleが公開しているリスク一覧を分かった上で始めるべきだ。

- **間違えたり予想外のことをしたりする**

  Geminiが違うボタンを押すこともあると思って任せる。バックアップをオンにし、結果はアプリで自分で確かめる。元に戻せない作業は自分でやる。

- **ウェブサイトだけでなくデスクトップアプリとも情報を共有する**

  作業中に見た内容や読んだ内容が別のアプリへ渡ることがある。あるアプリにあった情報が、許可した別のアプリの中に入るわけだ。

- **ログイン済みのアカウントと有効なセッションに届く**

  ヘルプはこの範囲がChromeだけでなく、Macの標準アプリの中のアカウントとセッションにも及ぶと書いている。すでにログインしているアプリは新しいログインなしで開く。

- **取り消せない操作がある**

  Geminiはファイルを変える前に一時コピーを作ろうとするが、アプリの仕組みによっては元に戻せない操作がある。

- **画面の見知らぬ内容がアプリの境界を越えさせる**

  あるアプリの画面にあった信頼できない文章がGeminiを操り、許可した別のアプリで仕事をさせることがある。プロンプトインジェクションだ。差出人の分からないメールやメッセージ、ウェブページ、文書を開いたまま任せず、許可アプリの一覧は小さく保つ。

- **コードエディタと開発ツールは危険を広げる**

  コードやテキストのエディタ、開発ツールに権限を与えると、シェルコマンドの実行やより広いファイルシステムの変更につながることがある。コマンドを直接見て理解できる場合でなければ許可一覧に入れない。

- **2段階認証の要求と番号を読める**

  デスクトップアプリやメッセージアプリに出る2段階認証の要求と番号を読み、触ることができる。認証番号が画面に出たままの状態で任せない。

- **第三者のアプリの規約はそのまま効く**

  一部のデスクトップアプリを自動化することは、そのアプリの利用規約とぶつかることがある。どのアプリにGeminiを使わせるかは利用者が選ぶ。

- **敏感な操作はやはり確認を求める**

  権限をAllowにしても、個人情報の共有、メール送信、データの完全削除、決済のような敏感な操作や入力が必要なときは、Geminiが先に確認を取る。2026年11月19日のリリースノートも、ログインや決済の前で止まり、敏感な操作の前に確認を求めることがあると書いている。

- **連携アプリの設定とMacのアプリ一覧は別に動く**

  Customize Connectorsで管理する連携アプリの権限はすべてのタスクスレッドに効き、AllowとAlways askから選ぶ。この設定はComputer useのBlocked appsとAllowed appsの一覧の代わりにはならない。MacアプリでGeminiが使えるブラウザもComputer useの設定で決める。

- **条件が合わなければ使えない**

  18歳未満や仕事・学校のアカウント、英語以外の言語、対応国以外ではこの機能は使えない。その場合は通常のGeminiチャットとSpeak to Windowだけを使う。

## Q&A

本文で触れていない例外と細かな違いだけをまとめた。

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Computer useはSpeak to Windowや連携アプリと何が違うのか</span></summary>
    <div class="qa-a"><p>Speak to Windowは音声の機能だ。fnキーを押したまま話すと、Geminiは音声を整え、選択中のウィンドウや選択した内容を文脈として受け取り、アクティブなウィンドウに返答を入れる。音声入力、文章の整え、ファイル要約、画像生成を任せられ、まだ順次展開している。</p><p>Computer useは仮想画面でアプリを直接クリックしたり入力したりスクロールしたりする作業だ。連携アプリはGoogle WorkspaceやGemini Notebook、YouTube Musicのように、Customize Connectorsで操作ごとにAllowかAlways askを決めるサービスだ。その操作権限はMacのブロック・許可アプリ一覧とは別に動く。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">別の機器からMacを操作させることはできるか</span></summary>
    <div class="qa-a"><p>ヘルプには、別の機器からMacの操作を頼んだときも、Geminiがそのアプリへの権限を持っていればデスクトップアプリの作業までできると書いてある。どのアプリを開けるかは同じComputer useの設定が決めるので、ブロックしたアプリには届かず、許可したアプリは再度聞かずに使う。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">12月15日の発表は4か国なのに、ヘルプは6か国なのはなぜか</span></summary>
    <div class="qa-a"><p>2026年12月15日のリリースノートは、米国・インド・日本・韓国の18歳以上の個人Googleアカウントに英語で無料開放すると書いた。ヘルプのWhat you needにはオーストラリアとカナダも加わっている。</p><p>リリースノートは発表時点を残した記録で、ヘルプは変わるたびに直す文書なので、自分のMacに機能が出るはずかを判断するときはヘルプの一覧を基準にする。両方とも英語、18歳以上、個人アカウントという条件は同じだ。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">どのブラウザを使い、有料プランだと何が変わるのか</span></summary>
    <div class="qa-a"><p>MacアプリでGeminiが使えるブラウザはComputer useの設定で管理する。gemini.google.comのSettings &gt; Browserでは、ブラウザを開く前に聞くAlways askにするか、聞かずにAllowにするかを決め、保存されたリモートブラウザのデータを消せる。</p><p>Google AIのサブスクリプションがあると、Preferencesで閲覧方法を選べる。Let Gemini decideは状況に応じて端末のChromeかリモートブラウザを使い、Remote browser onlyは離席して端末を使えないときに動く。リモートブラウザはログイン情報を含むCookieをセッションの間も保存するので、消す項目が別にある。</p></div>
  </details>
</div>
