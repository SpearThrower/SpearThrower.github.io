---
title: "Galaxy AIをオフにする方法：通話アシスト・Now nudge・文章作成アシストを切る手順とオンデバイス処理の設定"
date: 2027-01-01 18:00:00 +0900
lang: ja
translation_key: galaxy-ai-turn-off
permalink: /ja/posts/galaxy-ai-turn-off/
description: "Galaxy AIの通話アシスト・文章作成アシスト・Now nudgeを切る場所、キーボードのアイコンを消す手順、クラウド処理を止めるオンデバイス設定をSamsungの公式文書でまとめた。"
image:
  path: /assets/img/posts/2027-01-01-galaxy-ai-turn-off-cover.jpg
  alt: ""
toc: true
hidden: true
---

Galaxyの新しいスマートフォンでSamsungアカウントにサインインすると、Galaxy AIの機能はすべて自動でオンになり、それを一括で切るスイッチは用意されていない。通話アシストとNow nudge、文章作成アシストは設定のGalaxy AIの下でスイッチを個別に切り、クラウドへ出る処理を止める設定はそれとは別に一つある。

| 項目 | 初期状態 | 切る場所 | 変わること |
| --- | --- | --- | --- |
| 通話アシスト | サインインでオン | Galaxy AI > Call assist | 通話翻訳がオフ |
| 文章作成アシスト | サインインでオン | Galaxy AI > Writing assist | 校正・文体の提案がオフ |
| Now nudge | One UI 8.5以降 | Galaxy AI > Now nudge | 画面・フォームの提案がオフ |
| クラウド処理 | 許可 | Process data only on device | クラウド機能を制限 |
| 一括オフ | なし | 該当なし | 一つずつ切る |

## 何ができるか

Galaxy AIの設定は、通話中やキーボードでの入力中、画面を見ているときにどんな提案が出るか、そしてそのデータが端末の外に出るかどうかを決める。この設定は一括で切るのではなく、機能ごとのスイッチを一つずつ下ろす形で扱う。

Samsungアカウントにサインインすると、Galaxy AIの機能はすべて自動でオンになる。使うにはOne UI 6.1以降が必要で、提供される機能やメニュー名は端末とOSのバージョンによって違う。Galaxy AIのメニューは多くの端末でSettings > Galaxy AIにあり、一部のモデルはSettings > Advanced features > Galaxy AIやAwesome Intelligence、Intelligent featuresの中に置いている。

すべてを一度に切るスイッチは存在しない。Call assistのようなサブメニューでスイッチを一つずつ切るか、電話・ノート・カメラ・ギャラリー・Samsungメッセージ・Samsungヘルス・SmartThingsなど、その機能が付いているアプリの設定で切る。Samsungは設定を変えたあと端末を再起動すると変更が反映されると案内している。

Samsungは、一部のAI機能はシステムに組み込まれていて無効にできず、機能を切ると端末の性能や機能に影響が出る場合があると警告している。

通話アシストには、通話翻訳のように通話に結びついたAI機能が集まっている。文章作成アシストはSamsungキーボードで文字を打つときに出る機能を扱い、チャット翻訳とComposer、文体、スペルと文法がここに入る。文章作成アシストはOne UI 7で名前が変わるまでChat assistと呼ばれていた。

Now nudgeはより新しい機能で、One UI 8.5以降で使え、Galaxy S26シリーズなどが該当する。画面に映っている内容を読んで関連する操作を提案し、Personal data intelligenceに登録した名前や電話番号、メールアドレス、パスポート情報、ペット、関心事などの情報でフォームの自動入力も提案する。Samsungは、別に共有の同意をしない限りこの処理は端末の中で行うと説明している。

Galaxy AIの機能は、処理がどこで行われるかで二つに分かれる。Live TranslateとInterpreter、時刻と天気を映すアンビエント壁紙、ギャラリーの編集提案、Google MessagesのMagic Composeやメッセージ提案・書き直し提案は端末の中で処理される。自動書式設定、自動要約、自動修正、Generative Editのような画像編集はクラウドで処理される。

クラウド処理だけを止めるスイッチがもう一つある。Settings > Galaxy AI > Process data only on deviceをオンにすると処理は端末の中だけで行われ、クラウドに依存する機能は制限されるか止まる。AIを切るスイッチではなくクラウドを止めるスイッチなので、端末の中で動く機能はそのまま残る。

SamsungのOne UI 7紹介文書と2026年11月29日のGalaxy AI購入ガイドも、同じスイッチをプライバシー保護の仕組みとして紹介している。このスイッチをオンにするとクラウドに依存する機能が制限されるか無効になる点を、二つの文書とも改めて示している。

Redditのr/samsungとr/technologyでは、2026年2月27日のGalaxy S26発売のころ、AIの宣伝が過剰だという疲労感（u/amazinglover）や、AIだらけの端末を望まないときに選べるものは何かという疑問（u/sokos）、オンデバイス処理の約束を懐疑的に見る声（u/JDGumby）が並んだ。2026年1月15日にGalaxy AIを無料のまま維持すると伝えたスレッドでは、無料でも使わないという反応（u/littypika）や、そもそも消せるのかという質問（u/Bagel_Bear）が付いた。これらの問いに対する実際の答えはその間に位置する。機能を丸ごと削除することはできないが、一つずつ切ることはでき、クラウド処理は止められ、Personal Data Intelligenceにたまった情報も自分で管理できる。

[ここに実際に使ってみた2行メモを入れてください]

## 具体的な手順と使い方

変える場所はすべてスマートフォンの設定アプリの中にあり、Galaxy AIのメニューの位置はモデルとOne UIのバージョンで少しずつ違う。スイッチを一つずつ下ろし、最後に再起動するのが確実な順序だ。

### Galaxy AIメニューの場所を確認する

- 設定を開く: Settings > Galaxy AIに入る。一部のモデルではSettings > Advanced features > Galaxy AIやAwesome Intelligence、Intelligent featuresの中に同じ画面がある。
- サインイン状態を確認する: SamsungアカウントにサインインしているとGalaxy AIの機能は自動でオンになるので、メニューに入るとほとんどのスイッチがオンになっている。

### 通話アシストをオフにする

- Call assistを開く: Settings > Galaxy AI > Call assistに入る。
- 使わない機能を切る: Call assistの中のスイッチを一つずつ切る。
- 電話アプリの設定も見る: 通話に関わるAI機能は電話アプリ自身の設定にもスイッチがある場合がある。

### 文章作成アシストをオフにする

- Writing assistを開く: Settings > Galaxy AI > Writing assistに入る。
- 使わない項目を切る: Chat translation、Composer、Writing style、Spelling and grammarにそれぞれスイッチがある。
- キーボード設定で細かく調整する: Settings > General management > Samsung Keyboard settings > Smart typingに入ると、より細かい項目を触れる。
- ツールバーのアイコンを消す: 設定を切ってもSamsungキーボードのツールバーにある星三つのアイコンはそのまま残る。キーボードを開いてMore options（点三つ）、Add（プラス）、Writing assistの横のRemove（マイナス）、Doneの順に押すと消える。

### Now nudgeをオフにする

- One UIのバージョンを確認する: Now nudgeはOne UI 8.5以降で提供され、Galaxy S26シリーズなどが該当する。
- Now nudgeを切る: Settings > Galaxy AI > Now nudgeでスイッチを切る。
- Personal data intelligenceを切る: Settings > Galaxy AI > Now nudge > Personal data intelligenceに入り、一番上のトグルを切る。

### 端末の中だけで処理する

- オンデバイスのスイッチをオンにする: Settings > Galaxy AI > Process data only on deviceをオンにする。
- 残る機能を確認する: Live TranslateやInterpreterのように端末の中で処理される機能は動き続ける。
- 制限される機能を確認する: 自動書式設定、自動要約、自動修正、Generative Editのようにクラウドに依存する機能は制限されるか止まる。
- 端末を再起動する: 設定を変えたあとはスマートフォンを再起動する。

### 個別アプリの設定を確認する

- アプリごとの設定を開く: 電話、ノート、カメラ、ギャラリー、Samsungメッセージ、Samsungヘルス、SmartThingsのアプリはそれぞれ設定を持っている。そのアプリの設定でAI機能に関わる項目を確認する。
- 再起動後にもう一度確認する: Galaxy AIのメニューをもう一度開き、スイッチがオフのまま残っているかを見る。

## 使うときに気をつけること

Galaxy AIにはそもそも切れない部分があり、メニュー名や提供範囲もモデルとOne UIのバージョンで変わるので、案内と少し違う画面に出会うことがある。

- **システムに組み込まれたAIは完全には切れない**

  Samsungは、一部のAI機能はシステムに組み込まれていて無効にできず、切ると端末の性能や機能に影響が出る場合があると警告している。AIの要素をすべて消す選択肢は設定にない。

- **名前と提供範囲はバージョンごとに違う**

  One UI 6.1以降が基本条件だ。Chat assistはOne UI 7でWriting assistに名前が変わり、Now nudgeはOne UI 8.5以降にしかない。Galaxy AIのメニューもモデルによってSettings > Galaxy AIの下か、Advanced features、Awesome Intelligence、Intelligent featuresの下に置かれる。

- **キーボードのアイコンは別に消す**

  文章作成アシストの設定を切っても、Samsungキーボードのツールバーにある星三つのアイコンは消えない。ツールバーの編集から自分で外す必要がある。

- **自分で入力した情報は残ることがある**

  Samsung Newsroomは2025年7月7日、Personal Data Intelligenceを切ると分析されたデータは削除されると説明した。Manage personal dataに自分で入力した情報まで一緒に消されるという説明はない。

- **処理を制限するとクラウド機能は消える**

  Process data only on deviceをオンにすると、クラウドに依存する機能は制限されるか止まる。データが端末の外に出るのを止めるスイッチであって、AIを切るスイッチではない。

- **再起動を飛ばさない**

  Samsungは変更を反映するため端末を再起動するよう案内している。再起動しないと、機能が前のまま反応し続けることがある。

## Q&A

本文で扱っていない細かい点と例外だけを集めた。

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Galaxy AIは有料か、機能を切ると料金は変わるのか</span></summary>
    <div class="qa-a"><p>Galaxy AIの基本機能は無料で使える。Samsungが強化したAIや第三者のAIには別の規約と料金が付く場合がある。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Live Translateは電話の通話以外のどこで使えるのか</span></summary>
    <div class="qa-a"><p>One UI 7の時点で、Live Translateは20言語に対応し、WhatsApp、Facebook Messenger、Instagram、Signal、Line、WeChat、Telegram、Meet、Kakao Talkで使える。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">インターネットがつながっていなくても翻訳と通訳は動くのか</span></summary>
    <div class="qa-a"><p>Live TranslateとInterpreterは端末の中で処理されるので、言語パックをダウンロードしておけばオフラインでも動く。ただし通話そのものには通信網への接続が必要だ。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Personal data intelligenceにパスポート番号を登録した。どこで消せるのか</span></summary>
    <div class="qa-a"><p>Settings &gt; Galaxy AI &gt; Now nudge &gt; Personal data intelligenceの画面の一番下にあるManage personal dataで、登録した項目を消す。</p><p>機能を切る前にこの画面で先に消しておくと、残る情報の心配を減らせる。</p></div>
  </details>
</div>
