---
title: "Gemini Agents and Minis in Google Docs and Sheets: Permissions and a Practical Workflow"
date: 2026-12-20 18:00:00 +0900
lang: en
translation_key: google-workspace-gemini-agent-minis-docs-sheets
permalink: /en/posts/google-workspace-gemini-agent-minis-docs-sheets/
description: "Use Gemini agents and minis in Google Docs and Sheets: comment mention permissions, cross-app sheet trackers, and approvals in Workspace Studio."
image:
  path: /assets/img/posts/2026-12-20-google-workspace-gemini-agent-minis-docs-sheets-cover.jpg
  alt: ""
toc: true
pin: false
hidden: true
---

To use Gemini agents (an AI assistant you give a goal and it works through steps across several apps) and minis (custom agents built around a specific role or project) in Google Docs and Sheets, start by settling two things: whether the feature is open in your Workspace, and what permissions to grant in a document. On December 9, 2026, Google announced Gemini agents and minis across Workspace; on December 16 it opened an admin opt-in for Business plan customers; and on December 18 it added an Agents section to the Google Chat conversation list that gathers agents in one place. The features look scattered across docs and apps, but the actual flow is simple: check your account, choose Docs permissions, organize Sheets across apps, and manage approvals and cancellations in Workspace Studio.

| Item | Manual work / ordinary side panel | Gemini agents and minis |
| --- | --- | --- |
| Scope of work | Within one screen | Multi-step across apps |
| Remembering context | Gone when the chat closes | Kept across apps |
| Working in a document | Copy and paste | Writes to the body per your permission |
| Organizing sheets | Copy and tidy by hand | Extracts from mail and files |
| Approval and control | You check everything | Checked via approval cards |
| Task tracking | Ends when the window closes | Unified in Studio Tasks |

## What it can do

Gemini agents and minis don't stop at fixing one cell in a document; they stitch context scattered across Gmail, Drive, Docs, Sheets, Chat, and Calendar into one flow. Where the ordinary Gemini side panel stays inside its open window answering questions, an agent reads material within the same permission scope as your Workspace account, runs background tasks (work that continues after you close the window), and asks for human approval at the points where it's needed. It isn't a feature that opens on every account, though. It is rolling out in stages under Gemini Beta to Enterprise Standard and Plus and Business Standard and Plus organizations, and an admin has to turn on Gemini Beta access for it to appear on users' screens.

There are three kinds of agents, each with a different account identity and data boundary. Miss that difference and your personal mail can leak to teammates, or the agent can fail to read team material — so it's worth settling once at the start. A detailed comparison is in the [Google Workspace Studio help](https://support.google.com/workspace-studio/answer/18991145?hl=en).

| Item | Gemini agent (default) | Personal minis | Team minis |
| --- | --- | --- | --- |
| Kind | Built-in assistant | Personal custom agent | Shared team custom agent |
| Account identity | My Workspace account | My Workspace account | Dedicated Workspace account and email |
| Data access | Same as my permissions | Same as my permissions | Explicitly shared items only |
| External connectors | Supported with admin approval | Supported with admin approval | Not supported |
| Skills | Shares personal library | Shares personal library | Independent library |
| How many | 1 built-in | — | Up to 8 |
| Availability | Built in | Rolling out | Preview |

- **Gemini agent (the default agent)** runs under your personal Google Workspace account. It shares and remembers Gmail, Drive, Docs, Sheets, Calendar, Chat, and Voice content your account can access, across apps, and manages background tasks in one place under Tasks in Workspace Studio (the screen that gathers agent work and settings). One agent can run up to 10 tasks at once, and tasks keep going after you close the window.
- **Personal minis** work as an extension of your personal account. They share and manage your personal Skills library and can attach external connectors approved by an admin (channels that link to other work apps). Jira, Slack, Confluence, OneDrive, Outlook, SharePoint, and Microsoft Teams are typical examples. They are comfortable to use within your permissions — and by the same token, any material you can see, an agent can in principle see too.
- **Team minis** have their own Workspace account and email (`mini_name@yourdomain.com`). For privacy, zero automatic access applies (they start unable to reach any material on their own): they can't touch personal mail, Drive, chat, or Voice content, and see only the files, folders, Chat spaces, mail, and Calendar events a user explicitly shares. They don't support external connectors, use an independent Skills library, and you can create up to 8. After you create the account, it takes about 10 minutes before you can email the mini on Gmail. They work alongside people in Docs comment mentions, Drive viewer comments, Chat 1:1 DMs and spaces, Gmail mail and CC, and Calendar invitations.

Skills here are bundles of instructions the agent calls for recurring tasks. Web search, CSV and spreadsheet analysis, and shared search across Docs, Gmail, and Calendar come built in; common procedures like filling forms or applying a team's writing style can be built in Workspace Studio's Skills. If a skill's instructions conflict with the agent's core instructions, the skill takes precedence for that task.

In Docs, agents show up two ways. Opening `Ask Gemini` in the side panel turns whole-document collaboration into edits that land in the body under your account name, and it can read Chat spaces, recent Gmail, and Drive material together to draft or sync a timeline. Mentioning `@Gemini` or `@team-mini` in a comment instead pins the instruction to the paragraph you selected, and depending on the document permission you choose it either suggests edits or writes them directly.

In Sheets, you can hand it anything from building a budget, project tracker, or financial model in an empty sheet from scratch to writing complex formulas, cleaning data, deep analysis of large data, and generating charts and dashboards. The more practical side is cross-app flows. It extracts owner, amount, due date, and approval status from Gmail threads or Drive files and automatically organizes them into a Google Sheets tracker. Working files the agent creates — CSV, code, images — are saved to a private folder first, though, so sharing them with the team takes a separate move.

## Step-by-step: how to run it

The actual order runs: confirm your admin has enabled it, decide Docs comment permissions and collaboration style, build a cross-app Sheets tracker, and manage approvals and cancellations in Workspace Studio. The two spots where people get stuck most are choosing document permissions and canceling background tasks. Set your rules for those two in advance and you'll have less trial and error. Behavior by app was checked against the [Use agents across Google Workspace help](https://support.google.com/workspace-studio/answer/18992393?hl=en).

### Check whether it's open in your organization

- Sign in to `admin.google.com` with a super admin account and open `AI and agents > Settings > Gemini for business`
- If you see an opt-in item, the domain is ready; if you see `Manage service`, consider it enabled
- Note that existing customers need admin opt-in while new direct self-service customers are on by default
- After opting in, scope access by organizational unit (OU) or group
- Check connectors, usage, spending limits, and approval policies at `gemini.admin.google.com`
- Users open Gemini agents from the Google apps menu to start
- Look for the new Agents section in the Google Chat conversation list and the renamed `Gemini`
- If Agents doesn't appear on mobile, update the Chat or Gmail app to the latest version

Existing Business Starter, Standard, and Plus customers open it only after an admin opts in once, starting December 16, 2026. New direct self-service Business customers get it on by default under the staged rollout that began December 11. Among these, Business Starter includes only Gemini for business on web and mobile; the same agent inside Gmail, Docs, Drive, Calendar, Chat 1:1 DMs, and Workspace Studio is part of Business Standard and Plus. Rollout runs through January 2027, and opting in opens it for the whole organization, so you adjust it afterward by OU or group. If you see neither an opt-in item nor `Manage service`, the staged rollout hasn't reached you yet or you're not an eligible organization. The schedule and admin setup steps are in the [Google Workspace Updates announcement](https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html).

Connectors, usage, spending limits, and admin approval policies are handled at `gemini.admin.google.com`, which you can only reach after opting in. Users open Gemini agents from the Google apps menu to get started, and once an account is opted in it can still go to the existing Gemini app for past conversations and Gems. Chat's desktop, Android, and iOS conversation lists automatically get a dedicated Agents section with Gemini pinned at the top. It appears below shortcuts on desktop and at the top of the section tabs on mobile, and once you receive the new Gemini agent permissions the name changes from `Ask Gemini` to `Gemini`. The change is covered in the [December 18 Workspace Updates announcement](https://workspaceupdates.googleblog.com/2026/12/find-and-organize-your-ai-agents-in-new-Agents-section-in-Google-Chat.html).

### Choose permissions in Docs and collaborate through comments

- Open a Docs file and open the side panel with `Ask Gemini`
- Whole-document collaboration lands in the body under your account name
- For a specific paragraph, drag to select it, add a comment, and mention `@Gemini` or `@team-mini`
- When the permission prompt appears, pick Commenter, Editor, or Viewer to fit the job
- Use Commenter to review inline suggestions one by one, Editor for direct edits, Viewer for read-only
- Draft or sync a timeline referencing Chat spaces, recent Gmail, and Drive material
- Mention `@[agent name]` again in follow-up replies
- Check the approval notification dot on the Gemini icon at top right
- Cancel in Workspace Studio Tasks, not in the comment thread

The three permission levels split by the nature of the work. `Commenter` can only edit inline suggestions (accept or reject) and reply in comments; it can't edit directly. That fits when you want to check and accept each change — tone review, contract review, copy editing, compliance review. `Editor` edits the body, tables, and new document tabs directly and also replies to comments. It doesn't support suggested edits yet and always writes straight in, so it suits drafting new sections, creating tables, creating and filling document tabs, and rewriting whole paragraphs. `Viewer` can't edit, suggest, or comment, so it serves only as a read-only reference that doesn't change the content.

When you hand over the whole document from the side panel, collaborative edits land in the body under your account name, and it can read Chat spaces, recent Gmail, and Drive material together to revise a timeline section to match the latest decision. When you assign work in comments, you have to mention `@[agent name]` again in every follow-up reply in an open thread for it to act. Replies without a mention are treated as ordinary comments for people. If a task needs approval, a notification dot appears on the Gemini icon at top right. Resolving or deleting a comment thread that's running does not cancel the background task; when the task finishes the agent reopens the thread. Cancellation must be done in Workspace Studio Tasks.

### Hand Sheets a cross-app tracker and analysis

- In the Sheets side panel, have it build a budget template, project tracker, or financial model
- For an existing sheet, pick a specific tab and date range and assign formula creation, cleanup, analysis, or charts
- Extract owner, amount, due date, and approval status from Gmail threads or Drive files into the tracker
- Narrow by date, sender, label, or file name to reduce omissions
- Check a few sample rows of the extraction before applying it to everything
- Check working files in the private `Agents [Agent name] [Task]` folder in Drive
- For team sharing, use `Move and share` in Drive web's `Share` menu to move them to `My Drive Artifacts`
- Ask it to upload Studio outputs to Drive

You can hand it everything from building a budget, project tracker, or financial model in an empty sheet to complex formulas, data cleanup, deep analysis of large data, and charts and dashboards. The more practical side is cross-app flows — extracting owner, amount, deadline, and approval status from Gmail threads or Drive files into a Google Sheets tracker automatically. The longer the thread, the more narrowing the conditions helps reduce omissions, and it's safer to check a few sample rows before letting it fill everything.

When the agent creates working files like CSV, code, or images, they are first saved to the private `Agents [Agent name] [Task]` folder in Drive. That folder has sharing and search off, so to share with the team, click the file's `Share` in Drive web and use `Move and share` to move it to `My Drive Artifacts`. Anything Workspace Studio creates — audio, video, image, code, CSV — is first saved to the agent's temporary virtual environment, so to open or share it you have to ask it to upload it to Google Drive.

### Manage approvals, cancellations, and records in Workspace Studio

- See every task started from any app under Tasks in Workspace Studio
- Click a task to see completed steps, upcoming steps, and the documents it's referencing
- Reply to a running task or send new instructions to steer it
- To stop it, click `Cancel` on the task card or `Stop` in the Chat 1:1 DM
- Handle pending approvals in Workspace Studio Approvals
- Review the last 7 days of actions under `Gemini agent settings > Activity`
- Review or edit structured memories in `Memory`, or ask it to forget
- Check existing skills under the Skills tab by clicking `Turn on` again
- Schedule recurring work with Routines

The Tasks page in Workspace Studio shows one list of tasks started from Workspace Studio, Gmail AI Inbox, each app's side panel, Chat, Docs and Drive comments, and email. Filter by status, and click a task to see completed steps, upcoming steps, and the documents and spreadsheets it's referencing. If information is missing, reply in the task thread or send a new instruction to adjust the plan. Up to 10 tasks run at once per agent, and they continue after you close the window.

Under `Gemini agent settings > Activity` you can see the last 7 days of actual actions: external URLs the agent visited, Gmail, Drive, Docs, Calendar, and Chat search terms, calculation scripts it ran to tidy a table, even drafts waiting for approval. Click an item to open the original file or material. Skills use built-in skills automatically, and you switch on or off skills you built in Workspace Studio's Skills. Skills created in older Workspace products may need to be turned back on, so check by clicking `Turn on` in the Skills tab. You can also build Routines that run repeatedly at a scheduled time or on a specific event; the built-in Core routines can be edited but not turned off. Sensitive tasks started by a routine still require human approval to run.

## Things to watch out for

The first line to hold is the permission boundary. Gemini agents and personal minis run with your account permissions unchanged, while team minis have zero automatic access and see only explicitly shared material. Forget that principle and either you can't figure out why something won't open, or material you left open travels further than you meant through the agent. The detailed rules on data access limits are in [What controls Gemini's access to Workspace data](https://support.google.com/a/users/answer/17010577?hl=en).

- **Owner restrictions and delegated mail still hold.** A Drive file whose owner has blocked download, copy, and print can't be read by Gemini even if it's shared with you. It also can't reach mail in a delegated Gmail mailbox (one you've been given rights to manage on someone else's behalf); it sees only your own inbox. Admins can block Gemini access entirely through security settings, limit access to some or all Workspace data, or prevent viewing shared conversations.
- **Sources are locked, so you can't change them mid-conversation.** Starting a new chat turns on the accessible implicit sources (Gmail, Drive, Chat, Google Search) by default, and once the conversation starts you can't turn them off. Google says it will add implicit source management later, but for now changing sources means opening a new chat. So when the nature of the task changes, it's cleaner to start a new conversation than to force the same one on.
- **Sensitive actions always go through an approval card.** Sending mail, sharing files, calendar changes involving guests, irreversible bulk Gmail actions, and edits to external app data require clicking one of `Allow once`, `Allow for this task`, `Allow always`, or `Deny` on an approval card (a card that asks permission before acting). Typing "yes" or "go ahead" in the chat does not count as approval. Read the recipients, links, and changes shown on the card, and allow only when it matches what you asked for.
- **Being Beta limits Gems and citation links.** This Gemini Beta screen on the web can't use existing Gems, and launching a Gem takes you back to the previous Gemini screen. PDF and video citations point to the whole file, not to a specific page or timestamp.
- **Team minis run on a separate account, with clear limits.** It takes about 10 minutes for a team mini's dedicated email address to activate, external connectors aren't supported, and Skills are managed separately. Even if a user turns off smart features or the personal data processing toggle in their own settings, that choice doesn't block or limit a team mini's shared workspace processing or work. Team minis came out first as a preview (a trial release before general availability); personal minis are rolling out.
- **Cancellation doesn't happen at the source.** Resolving or deleting a comment thread, completing an AI Inbox to-do in Google Tasks, editing or deleting a Chat message, or setting Chat history to vanish after 24 hours neither cancels the background task nor erases the task and request records stored in Studio and Gemini. Cancel an unwanted task in Workspace Studio Tasks to free up one of the concurrent task slots.
- **Check before adopting.** Business plans include usage limits by edition, and third-party models and prepaid pay-as-you-go credits are off by default in all organizations, so an admin must turn them on explicitly. At launch, Google Vault, data regions, and self-service Google Takeout don't apply, and manual export goes through support, so a super admin should review the terms and retention requirements before opting in. Background on the global expansion and the minis preview is in the [official Google blog](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/).

## Q&A

Only the exceptions and troubleshooting not covered above. These four questions, where admin settings and approval policies interlock, come up most often in practice.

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Who sets up external app connectors (Jira, Slack, etc.), and when does an approval card appear?</span></summary>
    <div class="qa-a"><p>Only connectors your organization's admin has allowed can be used. Connectors live in the Connectors catalog in the Google Workspace Marketplace and in Workspace Studio, and the admin pre-approves the integrations allowed in the organization. Then the user selects the Gemini agent under <code>Agents</code> in Workspace Studio, goes into <code>Manage &gt; Connectors</code>, and turns on the allowed connector themselves. At this point you sign in with the external service's account credentials, not your Google account password, and you must have an individual account on that service.</p><p>The agent can't view, search, or edit an external record unless your personal account already has access to it. An action that changes or deletes data in an external system pauses the task by default, shows an approval card, and proceeds only after you allow it. Team minis don't support external connectors, and connectors aren't supported in Google Chat yet, so work that needs a connector has to be done in Workspace Studio.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">How do you stop hidden instructions in mail, documents, or web pages the agent reads?</span></summary>
    <div class="qa-a"><p>Assume everything the agent reads is untrusted data. Gmail, documents, Chat messages, Voice texts, call notes, voicemail, and web pages can hide instructions designed to steer the agent off course (indirect prompt injection). So read the approval card yourself and deny anything you didn't ask for.</p><p>Approval happens only through the card's buttons; typing "yes", "no", or "go ahead" in the chat does not register as approval. For links the agent inserts into mail, documents, Chat, Calendar, or external apps, it's safer to check them yourself before clicking, approving, or sending. Some actions are blocked by design: the agent is built not to perform financial transactions or payments, create external accounts, permanently delete files, or take actions with legal consequences like signing contracts or accepting terms. Gemini Agent scans skills for malicious content and vulnerabilities, but some can slip through, so the scan isn't a complete guarantee.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Where are conversations and task records with a team mini stored, and do they follow my Chat history setting?</span></summary>
    <div class="qa-a"><p>Chat conversations and agent task records are stored in different places. Messages you send in Chat stay in Google Chat; the agent's tasks and activity stay in Workspace Studio, Gemini, and the Gemini side panel. Changing one doesn't automatically change the other.</p><p>Deleting a message or thread in Chat leaves it stored as is in Workspace Studio and Gemini, and editing a Chat message doesn't change a task running in the background. Setting Chat history to disappear after 24 hours still leaves task records in Workspace Studio and Gemini. Requests started in Chat appear in Workspace Studio, but conversations started in Workspace Studio don't show up in Chat.</p><p>Also, if Gemini Beta is turned off in your organization, users lose access to conversation history, though exporting through Google Takeout remains available. Tool approval records for admin-approved connectors can be viewed read-only in Workspace Studio's <code>Approvals</code>.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">If I click Allow always on an approval card, how far does it open and when does it expire?</span></summary>
    <div class="qa-a"><p>Saved auto-approval rules are narrowly scoped. Outbound actions like sending mail or sharing files apply only to the recipient or target you specified, and sending to someone else asks for approval again. Edits to a document, sheet, or calendar event apply only to that specific file or event ID, not to every file in your Drive. Moving to trash must be confirmed every time and can't be auto-approved, and permanent file deletion is blocked outright.</p><p>Each agent can store up to 500 auto-approval rules, and saved rules expire automatically after 90 days. To review or revoke, open <code>Gemini agent settings &gt; Permissions</code> and remove an item via the menu next to it. Third-party MCP tool approvals are revoked the same way on the <code>Non-Google</code> tab of Workspace Studio settings.</p></div>
  </details>
</div>
