---
title: "How to Use Gemini Computer Use on a Mac for Free: Setup, Allowed and Blocked Apps, and Safety Limits"
date: 2026-12-30 18:10:00 +0900
lang: en
translation_key: gemini-computer-use-mac
permalink: /en/posts/gemini-computer-use-mac/
description: "How to set up Gemini Computer use on an Apple Silicon Mac for free, choose allowed and blocked apps, and limit the risks while it clicks and types for you."
image:
  path: /assets/img/posts/2026-12-30-gemini-computer-use-mac-cover.jpg
  alt: ""
toc: true
pin: false
hidden: true
---

Gemini's Computer use lets Gemini click, type, scroll, and walk through menus inside Mac apps for you, on a separate virtual display while you keep working in your own windows.

Since December 15, 2026, personal Google accounts aged 18 and over in the U.S., India, Japan, and Korea can use it for free in English, and the official help page also lists Australia and Canada.

Because it touches real apps and files rather than just answering in a chat box, the setup that matters most is deciding which apps it may open and keeping a way to stop it.

| Item | By hand | Computer use |
| --- | --- | --- |
| Where the work happens | Each app myself | Virtual screen |
| Repetition | Click after click | One description |
| Watching | I see everything | Live preview |
| Stopping | I let go | Stop task button |
| Access | None | Allowed app list |

## What it can do

Computer use turns a written request into real clicks and typing inside your Mac. You open the Gemini app on Mac, click Task below the chat box, mention `@Computer use`, and describe the job.

Gemini then runs it in its own virtual screen, so your desktop and cursor stay free while it works.

With permission, Gemini can click, type, scroll, and move through menu options, browse websites on your behalf, and carry information from one app into another. One of Google's own examples is pulling the details out of receipts in the Downloads folder and filling them into an expense report in tracking software.

Another imports a folder of trip photos into Lightroom, applies a lighting filter, cleans up background clutter, and exports 4K PNG files. It can also open a browser, find a seasonal background image, and set it as your desktop background.

Gemini can connect directly to apps that come with the Mac, such as Apple Messages and Apple Calendar, when you mention the app in your request, for example `@Apple Messages` followed by what you want done.

While a task runs, a live preview appears in the chat; click Full screen for a larger view, and click Stop task to end it at any time.

The requirements are narrow enough to check in a minute. You need to be 18 or older, signed in to a personal Google Account, and using the Gemini app on Mac in English, in Australia, Canada, India, Japan, Korea, or the United States. Work and school accounts cannot use this yet, even when the Gemini app itself works on them.

The Mac needs macOS Sequoia 15.0 or later, Apple Silicon, 8 GB of RAM or more, at least 200 MB of free disk space, and a stable internet connection.

Get the app from gemini.google/mac, since the release notes point to gemini.google/desktop, and check for updates under Gemini > Check for Updates > Install update. Option + Space opens the Gemini chat window quickly, and the shortcut can be changed in settings.

[Add your own two-line note about trying it here]

## How to set it up step by step

Setup comes down to four parts: installing the app, switching Computer use on, granting the two macOS permissions, and deciding which apps are allowed or blocked. It is safer to open one or two apps at first and add more as you learn how the agent behaves.

### Turning Computer use on

- Install the Mac app: download from gemini.google/mac, open the .dmg, drag Gemini into Applications, and sign in. Confirm the Mac meets the Sequoia 15.0, Apple Silicon, 8 GB RAM, and 200 MB disk requirements.
- Update the app: open Gemini, click Gemini in the top menu, then Check for Updates, and Install update if one is available. Some features stop working when the app is out of date.
- Open the Computer use settings: click Gemini Settings at the top of the screen, or press ⌘ + , and click Computer use in the side menu.
- Turn on Allow Gemini to work with your Mac: this switch is the master permission for desktop control.
- Grant macOS permissions: turn on Accessibility and Screen & System Audio Recording. Without both, Gemini cannot click or read what is on screen.
- Turn on Use on-demand file backups: this lets Gemini make a temporary copy of a file before changing it. Backups last 24 hours or until the next prompt.
- Add blocked apps: under Blocked apps, click Add app and pick each app Gemini should never open or use. Password managers and banking apps are the first ones to put here.
- Add allowed apps: under Allowed apps, click Add app to let Gemini open an app without asking again in the chat. To take an app off either list, hover over it and click Remove.

### Running a task

- Open Task: click Task below the chat box to hand Gemini a job instead of asking a question.
- Mention the tool and describe the job: type `@Computer use` and explain what to do, including which app, which file, and where the result goes. Specific steps lead to fewer wrong turns.
- Answer the first permission prompt: the first time Gemini works with an app it asks whether to deny, allow, or always allow. Always allow adds the app to Allowed apps in your settings. Don't allow and Allow once apply only to that step or chat and leave your settings unchanged.
- Watch the live preview: the app appears in the chat while Gemini works. Click Full screen if you want a larger view.
- Use built-in Mac apps directly: to work with Apple Messages, Apple Calendar, or another built-in app, mention that app in the request instead of relying on desktop clicks.
- Stop at any time: click Stop task to end the run in one click.

### Checking backups and undoing choices

- Open View backups: select the chat you want to review and open View backups to see the temporary copies Gemini made.
- Remember the limits of backups: backups stay for 24 hours or until the next prompt, and some apps cannot be backed up at all because of their own settings and permissions.
- Clean up the allowed list: if an app was added by Always allow, remove it from Allowed apps so Gemini asks again next time.

## Limits, risks, and safety rules

Computer use reaches into signed-in accounts and local files, and text that appears on screen can steer Gemini where you did not intend. Google publishes its own risk list, and it is worth reading before the first task.

- **Gemini can make mistakes and do unexpected things**

  Treat every run as an assistant that may click the wrong button. Keep backups on, and check results in the app before trusting them. For anything you cannot undo, do it yourself.

- **It can share information with desktop apps, not just websites**

  Gemini can pass along what it sees and reads while working across apps. Information shown in one app can end up inside another app you allowed.

- **It has access to logged-in accounts and active sessions**

  The help page notes this applies to native Mac desktop apps, not just Chrome. An app that is already signed in is reachable without a new login.

- **Some actions are irreversible**

  Gemini tries to create temporary backups before changing files, but some actions cannot be undone because of how the app itself works.

- **Untrusted content on screen can push Gemini across app boundaries**

  Text in one app can manipulate Gemini into acting in other allowed Mac apps. This is the prompt injection risk. Be careful with mail, messages, web pages, and documents from unknown senders, and keep the allowed app list small.

- **Code editors and developer tools widen the risk**

  Granting permission to code or text editors and developer tools can enable shell execution or broader file system changes. Keep those out of Allowed apps unless you are watching closely and understand the commands.

- **Gemini can read MFA prompts and codes**

  It can interact with multi-factor authentication prompts or codes that appear in desktop or messaging apps. Do not leave codes on screen while a task runs.

- **Third-party terms of service still apply**

  Automating some third-party desktop apps may conflict with those apps' Terms of Service. You are responsible for choosing which apps Gemini is instructed to use.

- **Sensitive actions still ask for confirmation**

  Even when an action is set to Allow, Gemini checks with you when it needs input and before sensitive actions such as sharing sensitive info, sending emails, permanently deleting data, or handling payments. The November 19, 2026 release note adds that Gemini pauses for logins or payments.

- **Connected Apps settings are separate from the Mac app lists**

  Permissions for Connected Apps are managed under Customize Connectors at gemini.google.com or in the Mac app, and they govern actions inside those services across all task threads. They do not replace the Blocked apps and Allowed apps lists in Computer use settings. For the Mac app, which browsers Gemini may use is also handled in Computer use settings.

## Q&A

Only the exceptions and details not covered above.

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">How is Computer use different from Speak to Window and Connected Apps?</span></summary>
    <div class="qa-a"><p>Speak to Window is a voice feature. Hold the fn key and speak, and Gemini cleans up the audio, takes the context of the highlighted window or selected content, and adds a response to the active window. It handles dictation, light edits, file summaries, and generated images, and it is still rolling out over time.</p><p>Computer use is a task that runs on its own virtual screen and clicks, types, and scrolls across apps while you keep working elsewhere. Connected Apps are services such as Google Workspace, Gemini Notebook, and YouTube Music whose actions Gemini can take through Customize Connectors, with Allow or Always ask set per action. Those action permissions are separate from the local Mac Blocked apps and Allowed apps lists.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Can Gemini control my Mac from another device?</span></summary>
    <div class="qa-a"><p>The help page says that when you ask Gemini to control your Mac from another device, it can work across desktop apps as long as Gemini has permission to work with that app. The same Computer use settings decide which apps it may open, so blocked apps stay out of reach and allowed apps open without asking again.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">The December 15 release note lists four countries, but the help page lists six. Which is right?</span></summary>
    <div class="qa-a"><p>The December 15, 2026 release note describes free access in English for personal Google accounts aged 18 and over in the U.S., India, Japan, and Korea. The help page's "What you need" section also lists Australia and Canada.</p><p>The release note records the launch day, while the help page is kept updated, so check the help page list when deciding whether the feature should appear on your Mac. Both sources agree on English, age 18 and over, and personal accounts.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">What browser does Gemini use, and what changes with a paid plan?</span></summary>
    <div class="qa-a"><p>For the Gemini app on Mac, which browsers Gemini can use is managed in Computer use settings. On the web at gemini.google.com, Settings > Browser controls whether Gemini asks before using a browser, with Allow or Always ask, and lets you delete saved remote browser data.</p><p>With a Google AI subscription, Preferences adds a choice of how Gemini browses. Let Gemini decide uses Chrome on your device or a remote browser depending on availability, and Remote browser only works when you are away and your device is unavailable. The remote browser keeps cookies with sign-in details between sessions, which is why there is a delete option.</p></div>
  </details>
</div>
