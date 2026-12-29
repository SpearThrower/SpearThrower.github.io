---
title: "Google Docs・SheetsでGeminiエージェントとミニ（Minis）を使う方法：権限設定と実践ワークフロー"
date: 2026-12-20 18:00:00 +0900
lang: ja
translation_key: google-workspace-gemini-agent-minis-docs-sheets
permalink: /ja/posts/google-workspace-gemini-agent-minis-docs-sheets/
description: "Google DocsとSheetsでGeminiエージェントとミニを使う方法から、コメントメンションの権限、シートのアプリ横断トラッカー、Workspace Studioの承認・キャンセル管理までまとめた。"
image:
  path: /assets/img/posts/2026-12-20-google-workspace-gemini-agent-minis-docs-sheets-cover.jpg
  alt: ""
toc: true
hidden: true
---

Google DocsとSheetsでGeminiエージェント（目標を1つ与えると複数のアプリを行き来しながら段階ごとの作業を処理するAIアシスタント）とミニ（特定の役割やプロジェクトに合わせて作るカスタムエージェント）を使うには、自分のWorkspaceで機能が開いているかと、文書にどんな権限を渡すかを先に決めればいい。Googleは2026年12月9日にGemini agentとminisをWorkspace全体へ拡大すると発表し、12月16日にはBusiness料金プランの顧客向けに管理者のオプトイン（管理者が設定を自分でオンにする手順）を開き、12月18日にはGoogle Chatの会話一覧にエージェントだけをまとめて見るAgentsセクションまで加えた。機能が複数の文書とアプリに散らばっていて複雑に見えるが、実際の流れはアカウントの確認、Docsの権限選択、Sheetsのアプリ横断整理、Workspace Studioの承認・キャンセル管理へと単純につながる。

| 項目 | 従来の手作業・一般のサイドパネル | Geminiエージェント・ミニ |
| --- | --- | --- |
| 作業範囲 | 1つの画面の中だけ | アプリをまたぐ多段階 |
| 文脈の記憶 | 会話を閉じたら終わり | アプリ全体で維持 |
| 文書の共同作業 | コピーして貼り付け | 権限どおり本文に反映 |
| シートの整理 | 手でコピー・整理 | メール・ファイルから抽出 |
| 承認・統制 | 人が全部確認 | 承認カードで確認 |
| 作業の追跡 | 窓を閉じたら終了 | Studio Tasksに統合 |

## 何ができるか

Geminiエージェントとミニは、文書の1マスを直してくれるだけで止まらず、Gmail・Drive・Docs・Sheets・Chat・Calendarに散らばった文脈を1つの流れにつなぐ。普通のGeminiサイドパネルが開いた窓の中で質問に答えるにとどまるなら、エージェントは自分のWorkspaceアカウントと同じ権限の範囲で資料を読み、バックグラウンドの作業（窓を閉じても裏で動き続ける仕事）を回し、必要な場面で人の承認を受ける形で動く。ただしどのアカウントでもすぐ開く機能ではない。Gemini BetaとしてEnterprise Standard・PlusとBusiness Standard・Plusの組織に順次配布中で、管理者がGemini Betaのアクセス権をオンにして初めて利用者の画面に出る。

エージェントは3種類に分かれ、それぞれアカウントの主体とデータの境界が違う。この違いを知らないと、個人のメールがチームメンバーに漏れたり、逆にチームの資料を読めなかったりするので、最初に一度整理しておくといい。詳しい比較は[Google Workspace Studioのヘルプ](https://support.google.com/workspace-studio/answer/18991145?hl=en)にまとまっている。

| 区分 | Gemini agent（基本） | Personal minis | Team minis |
| --- | --- | --- | --- |
| 性格 | 標準のアシスタント | 個人用のカスタムエージェント | チーム共用のカスタムエージェント |
| アカウントの主体 | 自分のWorkspaceアカウント | 自分のWorkspaceアカウント | 専用のWorkspaceアカウント・メール |
| データへのアクセス | 自分の権限と同じ | 自分の権限と同じ | 明示的に共有した分だけ |
| 外部コネクタ | 管理者の承認で対応 | 管理者の承認で対応 | 非対応 |
| Skills | 個人ライブラリを共有 | 個人ライブラリを共有 | 独立したライブラリ |
| 作成数 | 基本1つ | — | 最大8つ |
| 提供時期 | 標準提供 | 順次提供予定 | プレビュー |

- **Gemini agent（基本エージェント）**は、利用者の個人Google Workspaceアカウントで動く。自分のアカウントがアクセスできるGmail・Drive・Docs・Sheets・Calendar・Chat・Voiceのコンテンツをアプリ全体で共有して覚え、Workspace Studio（エージェントの作業と設定をまとめて管理する画面）のTasksでバックグラウンドの作業を一か所で管理する。エージェント1つあたり最大10件の作業を同時に回せて、窓を閉じても作業は続く。
- **Personal minis（個人用カスタムエージェント）**は、自分の個人アカウントの拡張として動く。個人のSkillsライブラリを共有して管理し、管理者が承認した外部コネクタ（ほかの業務アプリにつなげる通路）を付けられる。Jira、Slack、Confluence、OneDrive、Outlook、SharePoint、Microsoft Teamsなどが代表的だ。自分の権限の中で気軽に使えて便利だが、そのぶん自分が見られる資料は原則としてエージェントも見られる。
- **Team minis（チーム共同作業用のカスタムエージェント）**は、固有のWorkspaceアカウントとメール（`mini_name@yourdomain.com`）を持つ。個人情報の保護のため自動アクセスゼロ（zero automatic access、最初はどの資料にも自分からは触れない原則）が適用され、個人のメール・ドライブ・チャット・Voiceの中身にはアクセスできず、利用者が明示的に共有したファイル・フォルダ・Chatスペース・メール・カレンダーの予定だけを見る。外部コネクタには対応せず独立したSkillsライブラリを使い、最大8つまで作れる。アカウントを作ってからGmailでこのミニにメールを送れるまで約10分かかる。Docsのコメントメンション、Driveの閲覧者コメント、Chatの1:1 DMとスペース、Gmailのメール・CC、Calendarの招待で人のように一緒に働く。

ここでいうSkills（スキル）は、エージェントが繰り返しの作業に呼び出す指示の束だ。ウェブ検索、CSV・スプレッドシート分析、Docs・Gmail・Calendarの共有検索は基本スキルに入っていて、フォームの入力やチームの文体の適用のようによく使う手順はWorkspace StudioのSkillsで自分で作れる。スキルの指示がエージェントの核心の指示と衝突すると、その作業ではスキルが優先する。

Docsでエージェントは2つの形で現れる。サイドパネルで`Ask Gemini`を開くと、文書全体の共同編集が自分のアカウント名義で本文にすぐ反映され、Chatスペース・最近のGmail・Driveの資料を一緒に読んで下書きを書いたりタイムラインを同期したりできる。逆にコメントで`@Gemini`や`@チームミニ`をメンションすると、指定した段落を中心に指示が入り、自分が選んだ文書の権限に応じて提案だけしたり直接書き直したりする。

Sheetsでは、空のシートに予算・プロジェクトトラッカー・財務モデルを最初から作る仕事から、複雑な数式の生成、データ整理、大規模データの深い分析、グラフ・ダッシュボードの生成まで任せられる。もっと実用的なのはアプリ横断（複数のアプリを行き来する）の流れだ。GmailのスレッドやDriveのファイルから担当者・金額・締め切り・承認状態を抽出してGoogle Sheetsのトラッカーに自動で整理する、といったものだ。ただしエージェントが作ったCSV・コード・画像のような作業ファイルはまず非公開フォルダに保存されるので、チームに共有するならフォルダを移す段階を別に踏む必要がある。

## 具体的な実行方法と手順

実際の順番は、管理者の有効化の確認、Docsのコメント権限と共同作業の方式を決める、Sheetsのアプリ横断トラッカーを作る、Workspace Studioで承認・キャンセルを管理する、へと続く。途中で最もよく詰まるのは文書の権限選択とバックグラウンド作業のキャンセルだ。この2つを前もって基準にしておくと試行錯誤が減る。アプリごとの動き全体は[Use agents across Google Workspaceのヘルプ](https://support.google.com/workspace-studio/answer/18992393?hl=en)を基準に確認した。

### 自分の組織に門が開いたか確認する

- 最上位の管理者アカウントで`admin.google.com`にログインし、`AI and agents > Settings > Gemini for business`を開く
- オプトインの項目が見えればドメインの準備が完了、`Manage service`が見えれば有効化済みと確認する
- 既存の顧客は管理者のオプトイン、新規の直接セルフサービス顧客は既定でオンと分けて確認する
- オプトインのあと、組織単位（OU）やグループでアクセスの範囲を調整する
- `gemini.admin.google.com`でコネクタ・使用量・支出上限・承認ポリシーを確認する
- 利用者はGoogleアプリのメニューからGeminiエージェントを開いて始める
- Google Chatの会話一覧の新しいAgentsセクションと`Gemini`に変わった名前を確認する
- モバイルでAgentsセクションが見えなければ、ChatまたはGmailアプリを最新版に更新する

既存のBusiness Starter・Standard・Plusの顧客は、2026年12月16日から管理者が一度オプトインすると開く。一方、新規の直接セルフサービスBusinessの顧客は、12月11日から始まった順次配布に従って既定でオンの状態で開く。このうちBusiness StarterにはWeb・モバイルのGemini for businessだけが含まれ、Gmail・Docs・Drive・Calendar・Chatの1:1 DM・Workspace Studioの中で使う同じエージェントはBusiness Standard・Plusに入る。配布は2027年1月まで続き、オプトインすると組織全体に開くので、あとでOUやグループで調整する。オプトインの項目も`Manage service`も見えなければ、まだ順次配布が届いていないか対象外の組織だ。この日程と管理者設定の手順は[Google Workspace Updatesの告知](https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html)に載っている。

コネクタ・使用量・支出上限・管理者承認ポリシーは`gemini.admin.google.com`で扱い、このページは先にオプトインしないとアクセスできない。利用者はGoogleアプリのメニューからGeminiエージェントを開いて使い始め、すでにオプトインしたアカウントは以前の会話とGemsのために既存のGeminiアプリにもそのまま入れる。Chatのデスクトップ・Android・iOSの会話一覧には専用のAgentsセクションが自動ででき、Geminiが一番上に固定される。デスクトップではショートカットの下、モバイルではセクションタブの一番上に現れ、新しいGeminiエージェントの権限を受けると名前も`Ask Gemini`から`Gemini`に変わる。この変更は[12月18日のWorkspace Updates告知](https://workspaceupdates.googleblog.com/2026/12/find-and-organize-your-ai-agents-in-new-Agents-section-in-Google-Chat.html)にまとまっている。

### Docsで権限を選び、コメントで共同作業する

- Docsファイルを開き、`Ask Gemini`でサイドパネルを開く
- 文書全体の共同編集は自分のアカウント名義で本文にすぐ反映する
- 特定の段落はドラッグしてコメントを追加し、`@Gemini`または`@チームミニ`をメンションする
- 権限の案内が出たらCommenter・Editor・Viewerの中から作業に合うものを選ぶ
- インラインの提案を一つずつ確認するならCommenter、直接の修正はEditor、読み取り専用はViewerにする
- Chatスペース・最近のGmail・Driveの資料を参考に下書きを書いたりタイムラインを同期したりする
- 後続の返信には`@[エージェント名]`をもう一度メンションする
- 承認の通知ドットは右上のGeminiアイコンで確認する
- キャンセルはコメントスレッドではなくWorkspace Studio Tasksでする

権限の3段階は作業の性格で分かれる。`Commenter`はインラインの提案修正（受け入れ・拒否が可能）とコメントへの返信だけができ、直接の修正はできない。トーンの確認、契約書のレビュー、コピーエディティング、コンプライアンスの確認のように、変更を一つずつ確かめて受け入れたいときに合う。`Editor`は本文・表・新しい文書タブを直接修正し、コメントにも答える。ただ提案修正はまだ対応しておらず、いつもすぐ書き換えるので、新しいセクションの下書き、表の作成、文書タブの作成・入力、段落まるごとの書き直しに向く。`Viewer`は修正・提案・コメントのどれもできず、中身を変えない読み取り専用の参考資料としてだけ使う。

サイドパネルで文書全体を任せると、文書の共同編集が自分のアカウント名義で本文にすぐ反映され、Chatスペース・最近のGmail・Driveの資料を一緒に読んで最新の決定に合わせてタイムラインの節を直す、といった使い方ができる。コメントで作業を頼むときは、すでに開いているスレッドの後続の返信にも毎回`@[エージェント名]`を入れ直さないと動かない。メンションなしで書いた返信は、人に残した普通のコメントとしてだけ扱われる。承認が要る作業なら、右上のGeminiアイコンに通知ドットが付く。実行中のコメントスレッドを解決（Resolve）したり削除したりしてもバックグラウンドの作業はキャンセルされず、作業が終わるとエージェントがスレッドを開き直す。キャンセルは必ずWorkspace StudioのTasksでしなければならない。

### Sheetsでアプリ横断トラッカーと分析を任せる

- シートのサイドパネルで、予算テンプレート・プロジェクトトラッカー・財務モデルの構築を任せる
- 既存のシートは特定のタブと期間を決めて、数式の生成・データ整理・分析・グラフを任せる
- GmailのスレッドやDriveのファイルから担当者・金額・締め切り・承認状態を抽出してトラッカーに移す
- 期間・送信者・ラベル・ファイル名の条件で絞って抜けを減らす
- 抽出結果はサンプル数行を先に確認してから全体に反映する
- Driveの非公開`Agents [Agent name] [Task]`フォルダで作業ファイルを確認する
- チームへの共有はDriveのWebで`Share`の`Move and share`から`My Drive Artifacts`に移す
- Studioの成果物はGoogle Driveにアップロードしてと頼む

空のシートに予算・プロジェクトトラッカー・財務モデルを最初から作る仕事から、複雑な数式の生成、データ整理、大規模データの深い分析、グラフ・ダッシュボードの生成まで任せられる。もっと実用的なのはアプリ横断（複数のアプリを行き来する）の流れだ。GmailのスレッドやDriveのファイルから担当者・金額・締め切り・承認状態を抽出してGoogle Sheetsのトラッカーに自動で整理する、といったものだ。スレッドが長いほど条件で絞ったほうが抜けが減り、抽出結果が合っているかサンプル数行を先に確かめてから全体を埋めさせるのも安全だ。

エージェントがCSV・コード・画像のような作業ファイルを作ると、まずDriveの非公開`Agents [Agent name] [Task]`フォルダに保存される。このフォルダは共有と検索がオフなので、チームに共有するならDriveのWebでファイルの`Share`を押し、`Move and share`で`My Drive Artifacts`に移す。Workspace Studioで音声・動画・画像・コード・CSVを作ると、エージェントの一時的な仮想環境にまず保存されるので、直接開いたり共有したりするにはGoogle Driveにアップロードしてと頼む必要がある。

### Workspace Studioで承認・キャンセル・記録を管理する

- Workspace StudioのTasksで、すべてのアプリから始めた作業を確認する
- 作業を押して、完了した段階・予定の段階・参照中の文書を確認する
- 進行中の作業には答えたり新しい指示を送ったりして方向を調整する
- 止めるときは作業カードの`Cancel`か、Chatの1:1 DMの`Stop`を押す
- 承認待ちはWorkspace Studio Approvalsで処理する
- `Gemini agent settings > Activity`で過去7日の行動を点検する
- `Memory`で構造化された記憶を確認・修正したり、忘れてと頼んだりする
- Skillsタブで既存のスキルをもう一度`Turn on`して確認する
- 繰り返しの作業はRoutinesで予約実行する

Workspace StudioのTasksページは、Workspace Studio、Gmail AI Inbox、各アプリのサイドパネル、Chat、Docs・Driveのコメント、メールから始めた作業を1つの一覧で見せる。状態で絞り、作業をクリックして完了した段階・次に予定された段階・参照中の文書とスプレッドシートを確認できる。抜けた情報があれば作業スレッドで答えたり新しい指示を送ったりして計画を調整する。エージェントあたり最大10件の作業が同時に回り、窓を閉じても続く。

`Gemini agent settings > Activity`では、エージェントが訪れた外部URL、Gmail・Drive・Docs・Calendar・Chatの検索語、表を整理するために回した計算スクリプト、承認待ちの下書きまで、過去7日間の実際の行動を見られる。項目を押すと元のファイルや資料がすぐ開く。スキルは基本スキルを自動で使い、Workspace StudioのSkillsで自分で作ったスキルをオン・オフする。既存のWorkspace製品で作ったスキルはもう一度オンにしないといけないことがあるので、Skillsタブで`Turn on`を押して確認する。予約した時刻や特定のイベントのときに繰り返し実行するRoutinesも作れ、標準で入っているCoreルーティンは修正はできてもオフにはできない。ルーティンが始めた機微な作業も人の承認を経て初めて実行される。

## 適用時の注意点

最初に守るべき線は権限の境界だ。Gemini agentとpersonal minisは自分のアカウントの権限のまま動き、team minisは自動アクセスが0なので明示的に共有した資料だけを見る。この原則を忘れると、アクセスできない理由が見つからなかったり、逆に自分が開いておいた資料がエージェントを通して遠くまで流れたりすることがある。データアクセス制限の詳しい基準は[What controls Gemini's access to Workspace data](https://support.google.com/a/users/answer/17010577?hl=en)にまとまっている。

- **オーナーの制限と委任メールは破られない。** Driveファイルのオーナーがダウンロード・コピー・印刷を止めているファイルは、自分に共有されていてもGeminiは読めない。他人から委任された（ほかの人のメールボックスを代わりに管理する権限を受けた）Gmailのメールにもアクセスできず、自分の受信箱だけを見る。管理者はセキュリティ設定でGeminiのアクセスそのものを止めたり、Workspaceデータの一部・全部へのアクセスを制限したり、共有した会話の閲覧を止めたりできる。
- **ソースのロックのせいで、会話の途中でソースを変えられない。**新しいチャットを始めると、アクセスできる暗黙のソース（Gmail、Drive、Chat、Google Search）が既定でオンになり、会話が始まったあとは切れない。Googleは後で暗黙のソースの管理機能を追加すると案内しているが、今はソースを変えるなら新しいチャットを開く必要がある。だから作業の性格が変わったら、同じ会話を無理につなぐより新しい会話に切ったほうがすっきりする。
- **機微な実行は必ず承認カードを通る。** メールの送信、ファイルの共有、ゲストを含むカレンダーの変更、取り消せないGmailの一括作業、外部アプリのデータ修正は、承認カード（実行の前に許可するか聞くカード）で`Allow once`、`Allow for this task`、`Allow always`、`Deny`のどれかを押さないと実行されない。チャットに「yes」や「go ahead」と書いても承認にはならない。カードに表示された受信者、リンク、変更内容を読んで、自分が頼んだことだと確かめられたときだけ許可する。
- **BetaなのでGemsと引用表示に制限がある。** WebのこのGemini Betaの画面では既存のGemsを使えず、Gemsを実行すると以前のGemini画面に戻る。PDFと動画の引用はファイル全体を指すだけで、特定のページやタイムスタンプには結び付かない。
- **チームミニは別アカウントなので限界がはっきりしている。** チームミニが使う専用メールアドレスが有効になるまで約10分かかり、外部コネクタには対応せず、Skillsも別に管理する。利用者が自分の設定でスマート機能や個人データ処理のトグルをオフにしていても、その選択はチームミニの共有ワークスペースの処理や作業を止めたり制限したりしない。チームミニは先にプレビュー（正式リリース前の試験提供）として公開され、個人ミニは順次提供予定だ。
- **キャンセルは元の出所でしない。** コメントスレッドを解決したり削除したりすること、AI InboxのToDoをGoogle Tasksで完了すること、Chatのメッセージを修正・削除すること、Chatの履歴を24時間後に消えるように設定することは、バックグラウンドの作業をキャンセルせず、StudioとGeminiに保存された作業・リクエストの記録も消さない。望まない作業はWorkspace Studio Tasksでキャンセルしないと、同時作業の1枠も空かない。
- **導入前の確認事項。** Businessの料金プランにはエディションごとの使用上限が含まれ、サードパーティ製モデルと前払いの従量課金クレジットはすべての組織で既定オフなので、管理者が明示的にオンにする必要がある。リリースの時点ではGoogle Vault、データ地域、セルフサービスのGoogle Takeoutが適用されず、手動でのエクスポートはサポートチームを通すので、スーパー管理者はオプトインの前に規約と保存要件を先に確認したほうがいい。グローバル展開とミニのプレビューの背景は[Google公式ブログ](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/)で確認できる。

## Q&A

ここでは本文で扱わなかった例外とトラブルシューティングだけを扱う。管理者設定と承認ポリシーがかみ合う4つの質問が、実戦で最もよく引っかかる。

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">外部アプリのコネクタ（Jira・Slackなど）は誰が準備して、いつ承認カードが出るか</span></summary>
    <div class="qa-a"><p>組織の管理者が先に許可したコネクタだけを使える。コネクタはGoogle Workspace MarketplaceのConnectorsカタログとWorkspace Studioにあり、管理者が組織で許可する統合を前もって承認する。そのあと利用者がWorkspace Studioで<code>Agents</code>のGemini agentを選び、<code>Manage &gt; Connectors</code>に入って許可されたコネクタを自分でオンにする。このときGoogleアカウントのパスワードではなく、その外部サービスのアカウントの資格情報でログインする必要があり、そのサービスの個別アカウントを持っていなければならない。</p><p>エージェントは、自分の個人アカウントがすでにアクセス権を持つ外部レコードでなければ、閲覧・検索・修正ができない。外部システムのデータを変えたり消したりする作業は、既定で作業が止まって承認カードが出てから許可すると進む。ただteam minisは外部コネクタに対応せず、Google Chatでもコネクタはまだ対応していないので、コネクタが要る作業はWorkspace Studioでする必要がある。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">エージェントが読んだメール・文書・Webに隠れた指示が入っていたらどう防ぐか</span></summary>
    <div class="qa-a"><p>エージェントが読む内容はすべて信頼できないデータだと仮定すべきだ。Gmail、文書、Chatのメッセージ、Voiceの文字・通話メモ・ボイスメール、Webページには、エージェントを思わぬ方向に動かすよう仕組まれた隠し命令（間接インジェクション、indirect prompt injection）が潜んでいることがある。だから承認カードは中身を自分で読み、頼んでいない作業なら拒否する。</p><p>承認はカードのボタンでだけ行われ、チャットに「yes」「no」「go ahead」のような文字を書いても承認にはならない。エージェントがメール・文書・Chat・Calendar・外部アプリに差し込んだリンクも、押したり許可したり送ったりする前に自分で確かめるほうが安全だ。設計上で止められている作業もある。金融取引・決済、外部アカウントの作成、ファイルの完全削除、契約の署名や規約への同意のように法的な結果が伴う行動は、エージェントが行わないようになっている。スキルはGemini Agentが悪意ある内容や脆弱性を検査するが、一部は通ってしまうので検査は完全な保証ではない。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">チームミニと交わした会話・作業記録はどこに残り、自分のChat履歴設定に従うのか</span></summary>
    <div class="qa-a"><p>Chatの会話とエージェントの作業記録は別の場所に保存される。自分がChatに送ったメッセージはGoogle Chatに、エージェントの作業と活動はWorkspace Studio、Gemini、Geminiサイドパネルに残る。片方を変えてももう片方は自動では変わらない。</p><p>Chatでメッセージやスレッドを消してもWorkspace StudioとGeminiにはそのまま保存され、Chatのメッセージを修正してもバックグラウンドで回っている作業は変わらない。Chat履歴を24時間後に消えるように設定しても、作業記録はWorkspace StudioとGeminiに残る。Chatで始めたリクエストはWorkspace Studioに見えるが、Workspace Studioで始めた会話はChatに現れない。</p><p>また、組織でGemini Betaがオフになると利用者は会話記録にアクセスできなくなるが、Google Takeoutでエクスポートする道は残っている。管理者が承認したコネクタを通したツール承認の記録は、Workspace Studioの<code>Approvals</code>で読み取り専用で確認できる。</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">承認カードでAllow alwaysを押すとどこまで自動で開き、いつ解除されるか</span></summary>
    <div class="qa-a"><p>保存される自動承認の規則は狭く制限されている。メール送信・ファイル共有のような外へ出る作業は指定した受信者や対象にだけ適用され、別の人に送るならまた承認を求める。文書・シート・カレンダーの予定の修正はその特定のファイルやイベントIDにだけ適用され、自分のドライブの全ファイルに開くわけではない。ゴミ箱に移す作業は毎回確認が必要で自動承認には設定できず、ファイルの完全削除はそもそも止められている。</p><p>エージェントごとに自動承認の規則を最大500件まで保存でき、保存した規則は90日後に自動で失効する。確認と解除は<code>Gemini agent settings &gt; Permissions</code>で項目の横のメニューを押して外せばいい。サードパーティMCPツールの承認は、Workspace Studio設定の<code>Non-Google</code>タブから同じように解除する。</p></div>
  </details>
</div>
