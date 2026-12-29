---
title: "Notion Agentのルーティン予約実行法：個人ルーティンの設定とカスタムエージェントとの違いのまとめ"
date: 2026-12-27 18:05:00 +0900
lang: ja
translation_key: notion-agent-routines
permalink: /ja/posts/notion-agent-routines/
description: "Notion Agentのルーティンを予約実行する方法と、個人ルーティン・カスタムエージェントの違い、料金プランや権限の注意点を公式文書の基準でまとめた。"
image:
  path: /assets/img/posts/2026-12-27-notion-agent-routines-cover.jpg
  alt: ""
toc: true
hidden: true
---

Notionで繰り返しの業務を自動で回すには、まず個人用のルーティン（Routine）とチーム用のカスタムエージェント（Custom Agent）のどちらが自分の状況に合うか見分ける必要がある。ルーティンは、自分のNotionエージェントが決めた時刻に1人で働く最も単純な自動化で、カスタムエージェントは別の権限とイベントへの反応を備えたチームメンバーのような存在だ。

| 区分 | チャットで直接呼び出す | 個人ルーティン | カスタムエージェント |
| --- | --- | --- | --- |
| 開始 | 自分が質問する | 決めた時刻 | スケジュールとイベント |
| 権限 | 自分の権限のまま | 自分の権限のまま | 独自の権限 |
| 共有 | 自分だけが見る | 共有不可 | チーム全体 |
| モデル | チャットで選ぶ | Autoに固定 | 自分で選ぶ |
| 反応 | 自分が話しかけたとき | 決めた時刻 | 条件が合ったとき |
| 向く仕事 | 単発の質問 | 個人の繰り返し | チームの繰り返し |

## 何ができるか

[ルーティン](https://www.notion.com/help/set-a-routine-for-notion-agent)は、Notionエージェントに時間割を貼ってあげる機能だ。普段は自分が話しかけないと動かないエージェントが、決めておいた曜日と時刻に自分から同じ仕事をまたやる。

毎朝、夜の間に変わった議事録を要約させたり、月曜の朝ごとにToDoデータベースを整理させたりできる。公式文書は、毎日の要約や週次の整理のように規則的に繰り返す仕事を、ルーティンに向く例に挙げる。

作るためにメニューを探し回る必要はない。Notionエージェントとのチャットで「リマインドして」のように話しかけ、やることと周期を説明すれば、エージェントがその場でルーティンを作ってくれる。

作ったルーティンはLibraryですべて見られ、指示文と時間割もそこで直す。モバイルからもルーティンを作って回せる。

ただルーティンにははっきりした囲いがある。ルーティンは1人の持ち物なのでチームメンバーと分けて使えず、今は時間ベースのスケジュールだけに対応するので、ページが追加された瞬間のように出来事に反応する実行はできない。

だからチーム単位の自動化は[カスタムエージェント](https://www.notion.com/help/custom-agents)の担当だ。カスタムエージェントはサイドバーのAgentsに住む別のチームメンバーで、繰り返しのスケジュールとイベントトリガーを一緒に使える。

Slackチャンネルにバグ報告が上がったら担当者に回し、週次レポートを金曜ごとに作る、といった具合だ。Notionのコメントが付いたときや、データベースに新しい行が入ったとき、議事録が終わった瞬間にも反応する。

1人で使う要約と整理なら、ルーティンで十分だ。複数の人が同じ結果を見る必要があるか、イベントにすぐ反応する必要があるならカスタムエージェントを選ぶ。

## 具体的な実行方法と手順

設定は2つに分かれる。個人ルーティンはチャットの1行で作り、カスタムエージェントはSettingsでアクセスの範囲とトリガーを確認してから公開すると動き始める。

### 個人ルーティンを作り、Libraryで直す

- 繰り返す仕事を選ぶ — 毎日や毎週、同じ形で繰り返され、結果が合っているかすぐ分かる仕事から選ぶ。公式文書は毎日の要約や週次の整理のように決まった周期の作業を勧める。
- 料金プランを確認する — ルーティンはBusinessとEnterpriseの料金プランで使える。請求画面で自分のプランから確認する。
- チャットで頼む — Notionエージェントに「リマインドして」のように話しかけ、何をいつやるか書く。今は時間ベースのスケジュールだけなので、曜日と時刻をはっきり書く。
- 結果の形と置き場所を決める — どんな形に整理するか、結果をどのページやデータベースに残すか、誰が見るかまで一緒に頼む。
- Libraryで整える — 作ったルーティンはLibraryにまとまり、指示文と時間割をいつでも開いて直せる。
- クレジットを入れておく — ルーティンは持ち主のSelectクレジットを使う。クレジットが切れるとルーティンが止まり、作業を共有しているチャットに案内が上がる。
- モバイルからも回す — ルーティンは携帯からも作って実行できる。

### カスタムエージェントを作り、スケジュールとトリガーをかける

- Agentsで新しく作る — サイドバーのAgentsで+を押す。AIチャットで下書きを作る、テンプレートを選ぶ、空のエージェントから始める、のどれかを選ぶ。
- 指示文を書く — 望む結果を先に書き、実際の例を付ける。結果をどこに送るか、やってはいけないこと、新しい知らせがないときにどうするかまで書いておくと結果がぶれない。
- Tools and accessで範囲を決める — エージェントが読むNotionのページとデータベース、Slackチャンネル、カレンダー、メール、MCP（外部ツールをNotion AIにつなぐ規格）を自分で選ぶ。指示文にページのリンクを貼っておくだけではアクセス権は生まれない。
- Webアクセスを決める — 外の情報が要る仕事ならWeb accessをオンにし、社内の文書だけを扱うならオフにする。
- 繰り返しのスケジュールをかける — SettingsのTriggersでRecurringを足し、毎日・毎週・毎月・毎年と時刻、タイムゾーンを選ぶ。次の実行時刻を確認してから保存する。
- イベントトリガーを付ける — コメントの追加、データベースの行の追加・削除・プロパティ変更、ノートテイカー（Notionの自動議事録機能）の会議終了、Slackのメッセージ・絵文字リアクション・メンションを選ぶ。フィルターで特定のステータス値やキーワードだけを受け取るように絞る。
- 別のエージェントに仕事を渡す — Tools and accessに仕事を任せるカスタムエージェントを足し、Instructionsに何を渡すか書く。
- モデルを選んで公開する — SettingsのModelでAutoにするか作業に合うモデルを選び、Publishで公開する。管理者が止めているモデルはRestricted modelsの項目で見え、選べない。
- Runで先に試す — トリガーをオンにする前にRunを押して結果を見る。結果がよければスケジュールとトリガーをオンにする。
- Activityで確認する — 時計アイコンのActivityで、何が実行を始めたか、どこで失敗したかを見る。間違った結果なら指示文をもっと具体的に書き、抜けたデータはTools and accessにページとデータベースを足す。

### Slackと組み合わせて使う

- Slackワークスペースを先につなぐ — Slackの管理者がSlack AIコネクタでSlackワークスペースをNotionに先につないでおく必要がある。非公開チャンネルを見るなら自分のSlackアカウントも別に認証する。
- 同じメールで承認する — Notionアカウントと同じメールを使うSlackアカウントで要求権限を承認し、エージェントが出入りするチャンネルを選ぶ。
- メンショントリガーの条件 — Slackでエージェントを名前で呼ぶには、Slackワークスペースの管理者がメンバーのユーザーグループ作成を先に許可しないといけない。
- 入力中表示を切る — SlackトリガーのMore settingsでShow typing indicator in Slackをオフにする。

### 作り終えたら、運用しながら直す

運用のルールは[公式のベストプラクティス文書](https://www.notion.com/help/best-practices-for-creating-and-optimizing-a-custom-agent)を基準にする。

- バージョン履歴で戻す — Version historyで誰がいつ何を変えたかを見て、前のバージョンに戻す。
- メモリをオンにする — SettingsのAdvancedでMemoriesをオンにすると、会話で学んだ文脈を次の仕事に引き継ぐ。オフにしても保存された内容は残る。
- よく止まる実行を減らす — 最初は週次のスケジュールとチャンネル1つから始め、結果が安定してきたら周期を増やす。同じページを何度も読み直したり同じ動作を繰り返したりするなら、指示文を書き直す合図だ。

## 適用時の注意点

ルーティンとカスタムエージェントは、料金プラン、権限、クレジットという3つの壁で詰まりやすい。任せる前に下の項目から確認する。

- **クレジットが切れるとルーティンは止まる**

  ルーティンは持ち主のSelectクレジットを使い、モデルもいつもAutoしか使わないので、チャットで選んだモデルは適用されない。クレジットが切れるとルーティンが止まり、作業を共有しているチャットに案内が上がる。

  持ち主にクレジットが再び入ると、ルーティンが自分から動き始める。別に再開ボタンを探す必要はない。

  カスタムエージェントは基本で持ち主のSelectクレジットを使い、ワークスペースのクレジットを許可すればそちらからも使う。Creditsタブで資金の出所を変え、必ず回らないといけないエージェントは上限をUnlimitedにして停止を防ぐ。

- **ルーティンは個人専用で、チームの仕事はカスタムエージェントの担当だ**

  ルーティンは1人に属しチームメンバーと共有できないので、チーム全体が同じ周期で回す必要があるならカスタムエージェントを作る。

  カスタムエージェントはNotionエージェントと違い、作った人や呼んだ人の権限を引き継がない。だから自分が直接見られないページやデータベースの行でも、エージェントが見ていれば回答として出してくることがある。

  財務チームが作ったBudgetBotの例が代表的だ。予算文書が非公開でも、BudgetBotにアクセス権を渡した部門長はその文書の中身を聞ける。

- **権限の継承（ほかの人の権限をそのまま引き継ぐこと）がない意味を正確に知る**

  カスタムエージェントは[自分の権限](https://www.notion.com/help/custom-agents-sharing-and-permissions)だけで動くので、アクセス権を渡していないページは読めない。指示文にページをリンクしても、Tools and accessに載せなければアクセス権は生まれない。

  新しいエージェントはワークスペース全体へのアクセス権なしで始まり、全体公開はCan viewまでしか渡せない。ゲストと制限されたメンバーはカスタムエージェントを作ったり質問したりできない。

  ページやデータベースの持ち主は、Shareメニューでエージェントを外せばいつでもアクセスを切れ、ツールのTools and accessからリソースを外せばすぐ反映される。

- **権限の等級3つを見分ける**

  Can view and interactはエージェントを実行し、設定と指示文を読み取り専用で見る。Can editは指示文と設定を直し、すべての利用者の会話を閲覧し、ページとデータベースを足したり外したりする。

  Full accessは共有と削除まで行う。エージェントを広く共有する前に、Tools and accessに何が入っているか先に確認する。

- **料金プランとプラットフォームの制限**

  ルーティンとカスタムエージェントはどちらもBusinessとEnterpriseの料金プランで使える。カスタムエージェントはデスクトップかWebでだけ作って編集し、ルーティンはモバイルからも作って実行する。

  ルーティンはまだ時間ベースのスケジュールだけに対応する。イベントに反応する自動化が要るなら、カスタムエージェントのトリガーを使う。

## Q&A

本文で扱わなかった例外と境界の状況だけを選んだ。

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">エージェントを共有したら、自分が見られない非公開ページの中身を回答として出してきた</span></summary>
    <div class="qa-a"><p>カスタムエージェントは、呼んだ人ではなく自分の権限で答える。だからエージェントが見られる非公開ページやデータベースの行は、利用者もエージェントを通して見られる。</p><p>ページやデータベースの持ち主は、Shareメニューでそのエージェントを外せばすぐアクセスを切れる。エージェントの管理者はTools and accessからリソースを外すか、その人のエージェントへのアクセスを取り上げる。</p><p>人を非公開ページから外しても、その人がエージェントを使い続けられるなら、エージェントを通して情報を得る。完全に止めるにはリソースかエージェントへのアクセスを切り、Enterpriseの管理者は<a href="https://www.notion.com/help/custom-agents-sharing-and-permissions">Agent Directory</a>で権限を直す。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">複製したカスタムエージェントでSlackの接続と実行記録が消えた理由は</span></summary>
    <div class="qa-a"><p>Duplicateは自分の権限を基準に、指示文と自分が見られるページ・データベース・トリガーだけを持っていく。自分のアクセス権がないページのリンクはno-accessチップとして残り、リソースには加えない。</p><p>Slackのような接続ツールとWorkerの設定、実行記録、クレジット上限は複製に付いてこない。モデルは元と同じものを使うので、クレジットを多く食うモデルなら複製も同じようにクレジットを使う。</p><p>Slackは複製で認証し直し、トリガーが移ったか確認する。複製は非公開で始まるので、共有は準備が終わってからにする。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">エージェントを作った人がワークスペースを離れたら、自動実行はどうなるか</span></summary>
    <div class="qa-a"><p>Enterpriseの管理者はSettings &gt; MembersのRecently Leftタブで、離れた利用者の非公開エージェントを見つけて新しい持ち主に移す。持ち主なしで7日過ぎるとエージェントが止まる。</p><p>Enterpriseの管理者は<a href="https://www.notion.com/help/custom-agents-sharing-and-permissions">所有権の移転と権限管理</a>の文書に書かれたとおりに権限の変更と削除まででき、Public APIでも持ち主を移せる。Businessの管理者は、持ち主のいない非公開エージェントのクレジット使用量を見て上限を決めたり一時停止したりする。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">ルーティンがSelectクレジット不足で止まったのに、またオンにするボタンが見えない</span></summary>
    <div class="qa-a"><p>ルーティンは持ち主にSelectクレジットが再び入ると自分から動き始める。止まると作業を共有しているチャットに案内が上がるので、そのチャットで状態を確認する。</p><p>ルーティンはモデルをいつもAutoで使うので、チャットで別のモデルを選んでおいても役に立たない。クレジットを節約するなら<a href="https://www.notion.com/help/set-a-routine-for-notion-agent">Library</a>で周期を増やすか、要らなくなったルーティンを整理する。</p></div>
  </details>
</div>
