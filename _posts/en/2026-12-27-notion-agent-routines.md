---
title: "Scheduling Notion Agent Routines: Personal Routine Setup and How Custom Agents Differ"
date: 2026-12-27 18:05:00 +0900
lang: en
translation_key: notion-agent-routines
permalink: /en/posts/notion-agent-routines/
description: "How to schedule Notion Agent routines, how they differ from custom agents, and the plan, credit, and permission caveats, from official docs."
image:
  path: /assets/img/posts/2026-12-27-notion-agent-routines-cover.jpg
  alt: ""
toc: true
pin: false
hidden: true
---

To automate recurring work in Notion, first decide which fits your situation: a personal routine or a team custom agent. A routine is the simplest automation — your Notion Agent works alone at a time you set. A custom agent is more like a teammate with its own permissions and event triggers.

| Item | Calling in chat | Personal routine | Custom agent |
| --- | --- | --- | --- |
| Start | I ask | Set time | Schedule and events |
| Permission | My permissions | My permissions | Its own permissions |
| Sharing | Only me | Can't share | Whole team |
| Model | Choose in chat | Fixed to Auto | Choose yourself |
| Reacts | When I speak | At the set time | When a condition matches |
| Best for | One-off questions | Personal repetition | Team repetition |

## What it can do

[Routines](https://www.notion.com/help/set-a-routine-for-notion-agent) put a timetable on Notion Agent. An agent that normally moves only when you talk to it repeats the same job by itself at the day and time you set.

You can have it summarize meeting notes that changed overnight every morning, or tidy a to-do database every Monday morning. The official docs give daily summaries and weekly cleanup as examples that suit routines.

You don't need to dig through menus to create one. In chat with Notion Agent, just say something like "remind me" and describe the task and frequency, and the agent creates the routine on the spot.

Every routine you make appears in Library, where you also edit its instructions and schedule. You can create and run routines on mobile too.

Routines do have a clear fence around them. A routine belongs to one person and can't be shared with teammates, and for now it supports only time-based schedules, so it can't run in reaction to an event like a page being added.

So team-level automation belongs to [custom agents](https://www.notion.com/help/custom-agents). A custom agent lives in Agents on the sidebar as a separate teammate and can use both recurring schedules and event triggers.

For example, when a bug report lands in a Slack channel it forwards it to the owner and builds a weekly report every Friday. It also reacts at the moment a Notion comment appears, a new row enters a database, or a meeting ends.

If it's a summary or cleanup you use alone, a routine is enough. If several people need to see the same result or it must react to events right away, pick a custom agent.

## Step-by-step: how to run it

Setup splits into two tracks. A personal routine takes one line of chat; a custom agent starts running only after you check its access scope and triggers in Settings and publish it.

### Create a personal routine and edit it in Library

- Pick a recurring task — start with something that repeats daily or weekly and whose result you can judge right away. The official docs recommend fixed-interval work like daily summaries and weekly cleanup.
- Check your plan — routines are available on Business and Enterprise plans. Check your plan on the billing screen first.
- Ask in chat — say something like "remind me" to Notion Agent and state what to do and when. Only time-based schedules are supported for now, so give the day and time explicitly.
- Decide the output format and location — say how to format it, which page or database to leave the result on, and who should see it.
- Polish in Library — created routines gather in Library, where you open and edit instructions and schedule anytime.
- Keep credits topped up — routines use the owner's Select credits. If credits run out the routine stops and a notice goes up in the chat sharing the task.
- Run it on mobile too — routines can be created and run on a phone.

### Create a custom agent and set schedules and triggers

- Create in Agents — click + in Agents on the sidebar. Choose to draft with AI chat, pick a template, or start from a blank agent.
- Write the instructions — state the result you want first and attach real examples. Writing where to send the result, what not to do, and what to do when there's no news keeps the output steady.
- Set the scope in Tools and access — pick the Notion pages and databases, Slack channels, calendars, mail, and MCP (the standard connecting external tools to Notion AI) the agent will read. Linking a page in the instructions alone doesn't grant access.
- Decide web access — turn Web access on if the task needs outside information, off if it handles only internal documents.
- Set a recurring schedule — in Settings under Triggers, add Recurring and choose daily, weekly, monthly, or yearly, plus the time and time zone. Check the next run time, then save.
- Add event triggers — choose a comment added, database row added, deleted, or property changed, Notetaker (Notion's automatic meeting notes) meeting ended, or Slack message, emoji reaction, or mention. Narrow with a filter so only specific status values or keywords come through.
- Hand off to another agent — add the custom agent you'll assign work to in Tools and access and write in Instructions what to hand off.
- Pick a model and publish — in Settings under Model, leave Auto or choose a model for the job, then publish with Publish. Models an admin has blocked appear under Restricted models and can't be chosen.
- Test with Run first — before turning triggers on, click Run to see the result. Turn on the schedule and triggers when the result looks right.
- Check Activity — in Activity under the clock icon, see what started a run and where it failed. For a wrong result, write more specific instructions; for missing data, add pages and databases in Tools and access.

### Using it with Slack

- Connect the Slack workspace first — a Slack admin must connect the Slack workspace to Notion with the Slack AI connector first. To see private channels, authenticate your own Slack account separately.
- Approve with the same email — approve the requested permission with a Slack account using the same email as your Notion account, and choose the channels the agent can enter.
- Condition for mention triggers — to call the agent by name in Slack, the Slack workspace admin must first allow members to create user groups.
- Turn off the typing indicator — under More settings for a Slack trigger, turn off Show typing indicator in Slack.

### After it's built, run it and refine

Take the operating rules from the [official best practices](https://www.notion.com/help/best-practices-for-creating-and-optimizing-a-custom-agent).

- Roll back with version history — in Version history, see who changed what and when, and revert to an earlier version.
- Turn on memory — turning on Memories under Settings > Advanced carries context learned from conversations into the next task. Turning it off doesn't delete what's stored.
- Reduce runs that keep stalling — start with one weekly schedule and one channel, and increase frequency once results are stable. Re-reading the same page or repeating the same action is a sign to rewrite the instructions.

## Things to watch out for

Routines and custom agents run into three walls: plan, permissions, and credits. Check these before you hand over work.

- **When credits run out, routines stop**

  A routine uses the owner's Select credits and always uses only the Auto model, so a model you picked in chat doesn't apply. When credits run out the routine stops and a notice goes up in the chat sharing the task.

  Once credits are replenished for the owner, the routine starts running on its own. There's no resume button to look for.

  A custom agent uses the owner's Select credits by default and also draws on workspace credits if allowed. Change the funding source on the Credits tab, and set the limit to Unlimited for agents that must keep running so they don't stop.

- **Routines are personal; team work belongs to custom agents**

  A routine belongs to one person and can't be shared with teammates, so if the whole team needs the same cadence, create a custom agent.

  Unlike Notion Agent, a custom agent doesn't inherit the permissions of whoever built it or calls it. So it can surface a page or database row you can't see yourself, as long as the agent can see it.

  The BudgetBot example the finance team built is typical. Even if the budget document is private, a department head who gave BudgetBot access can ask it about the document's contents.

- **Understand what 'no permission inheritance' means**

  A custom agent acts only on [its own permissions](https://www.notion.com/help/custom-agents-sharing-and-permissions), so it can't read a page you didn't give it access to. Linking a page in the instructions doesn't grant access unless you add it to Tools and access.

  A new agent starts without workspace-wide access, and public sharing can only be set to Can view. Guests and restricted members can't create or question a custom agent.

  A page or database owner can cut access anytime by removing the agent in the Share menu, and removing a resource in the tool's Tools and access takes effect immediately.

- **Tell the three permission levels apart**

  Can view and interact lets someone run the agent and read settings and instructions read-only. Can edit lets them change instructions and settings, view every user's conversations, and add or remove pages and databases.

  Full access adds sharing and deletion. Before sharing an agent widely, check what's in Tools and access first.

- **Plan and platform limits**

  Both routines and custom agents are available on Business and Enterprise plans. Custom agents can be created and edited only on desktop or web, while routines can also be created and run on mobile.

  Routines still support only time-based schedules. If you need automation that reacts to events, use custom agent triggers.

## Q&A

Only the exceptions and edge cases not covered above.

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">After sharing an agent, it answered with the contents of a private page I can't see</span></summary>
    <div class="qa-a"><p>A custom agent answers with its own permissions, not the caller's. So a private page or database row the agent can see can also be seen by a user through the agent.</p><p>The page or database owner cuts access immediately by removing the agent in the Share menu. The agent's manager removes the resource in Tools and access or revokes that person's access to the agent.</p><p>Removing a person from a private page still lets them get the information through the agent if they can keep using it. To block it fully, cut the resource or agent access, and Enterprise admins change permissions in the <a href="https://www.notion.com/help/custom-agents-sharing-and-permissions">Agent Directory</a>.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Why did the Slack connection and run history disappear from a duplicated custom agent?</span></summary>
    <div class="qa-a"><p>Duplicate copies the instructions and only the pages, databases, and triggers you can see under your own permissions. A link to a page you can't access stays as a no-access chip and isn't added to the resources.</p><p>Connected tools like Slack, Worker settings, run history, and credit limits don't come with the copy. The model is the same as the original, so if it's a credit-hungry model the copy spends credits the same way.</p><p>Re-authenticate Slack on the copy and check that triggers carried over. A copy starts private, so share it after setup is done.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">What happens to scheduled runs if the person who built the agent leaves the workspace?</span></summary>
    <div class="qa-a"><p>Enterprise admins find a departed user's private agents under Settings &gt; Members in the Recently Left tab and transfer them to a new owner. After 7 days without an owner, the agent stops.</p><p>Enterprise admins can change permissions and delete as described in the <a href="https://www.notion.com/help/custom-agents-sharing-and-permissions">ownership transfer and permission management</a> doc, and can transfer ownership via the Public API too. Business admins see the credit usage of private agents without an owner and set a limit or pause them.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">My routine stopped for lack of Select credits and there's no button to turn it back on</span></summary>
    <div class="qa-a"><p>A routine starts running again on its own once Select credits are replenished for the owner. When it stops, a notice goes up in the chat sharing the task, so check its status there.</p><p>Routines always use the Auto model, so picking a different model in chat makes no difference. To save credits, make the interval longer in <a href="https://www.notion.com/help/set-a-routine-for-notion-agent">Library</a> or clean up routines you no longer need.</p></div>
  </details>
</div>
