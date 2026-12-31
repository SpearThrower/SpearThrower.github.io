---
title: "Claude Quick Write: Dictate and Draft in Any App on Mac, Windows, and Linux"
date: 2026-12-29 18:10:00 +0900
lang: en
translation_key: claude-quick-write-guide
permalink: /en/posts/claude-quick-write-guide/
description: "How to set up Claude Quick Write on macOS, Windows, and Linux X11, which key does what, and where it stops working, following the official docs."
image:
  path: /assets/img/posts/2026-12-29-claude-quick-write-guide-cover.jpg
  alt: ""
toc: true
pin: false
hidden: true
---

Claude Quick Write puts a dictation key and two writing shortcuts inside whatever app your cursor is already in, so you don't have to copy text out of a Claude chat and paste it back. It arrived in [beta on December 17, 2026](https://claude.com/changelog/dictate-with-quick-write), in the Claude Desktop app for macOS, Windows, and Linux.

| Item | Copy and paste | Quick Write |
| --- | --- | --- |
| Where I write | Claude chat window | Cursor in current app |
| Order | Copy, then paste | Hold key, speak |
| Drafting | Ask in chat | Ask on the spot |
| Editing text | Select, back to chat | Select, ask right there |
| Setup | None needed | Turn on dictation |

## What it can do

Quick Write lives in the Claude Desktop app, but the text lands in other apps. Click where the text should go, hold a key, and let go when you finish; what you said appears at the cursor.

The three keys split the work. Dictate carries your words as you said them, a spoken request asks Claude to draft or edit, and a typed request sends the same kind of ask as text.

System requirements are [Claude Desktop 19.28495.0 or later](https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop). On macOS you need 14 or later, and on Linux you need an X11 session because Wayland isn't supported. The beta is open on Free, Pro, Max, and Ultra plans and isn't available on Team or Enterprise yet. On a computer managed by a school or company, an admin has to enable it.

The dictation key is Right Command on macOS and Right Ctrl on Windows and Linux. Claude listens only while you hold the key, and letting go ends the input.

With Clean up dictation on, Claude tidies slips and self-corrections. The [official post](https://claude.com/resources/articles/talk-instead-of-type) shows "Let's meet at 3, actually, make it 4" becoming "Let's meet at 4". Cleanup is on by default and can be turned off in settings.

If there's nowhere to type, the dictated text goes to your clipboard instead. Dictation covers 60 languages with non-English ones in beta, and voice mode covers 50 languages.

To ask by voice, hold Right Command and Right Option on macOS, or Right Ctrl and Right Shift on Windows and Linux, then say what you want. Say something like "reply that Thursday works" and Claude drafts a reply or edits the text for you.

The typed request uses Right Option on macOS and Right Alt on Windows and Linux. Hold the key and type the request. It fits when you already know the exact wording, or when you need names and numbers that are awkward to say out loud.

[Add a two-line note here about what you tried yourself]

## Step-by-step: how to run it

Setup takes one switch and one permission step. After that you move between apps and use three keys to dictate or ask for writing without opening Claude.

### Turn Quick Write on

- Update Claude Desktop: you need version 19.28495.0 or later. macOS 14 or later, Windows, or Linux with X11.
- Open the setting: in Claude Desktop go to Settings > Desktop app. On the older settings layout the same controls sit under Settings > System, under This computer.
- Turn on Dictate anywhere: flip the switch under Quick write.
- Read the data notice: read what gets sent, then click "Got it." Turning the same switch off stops the feature anytime.
- Allow macOS permissions: grant Accessibility and Microphone access. Without them a held key does nothing or no audio comes in.
- Check plan and managed device: the beta covers Free, Pro, Max, and Ultra plans, not Team or Enterprise. On a managed computer, ask an admin to allow it.

### Use the three keys

- Dictate a sentence: click the field where the text should go, hold Right Command or Right Ctrl, and speak. Let go when you're done.
- Trust the cleanup: with Clean up dictation on, a spoken correction like "meet at 3, no, 4" ends up as the final intent.
- Get your raw words: pressing Esc while Claude is cleaning up types the text exactly as you said it.
- Ask by voice: hold Right Command + Right Option, or Right Ctrl + Right Shift, and say what you need. Something like "tell him Thursday is fine and ask if 2 works" comes back as a draft reply.
- Ask by typing: hold Right Option or Right Alt and type the request. This is the option for quiet rooms or exact names and figures.
- Check the preview: short new text is usually typed right away. Longer text and questions show up as a preview or answer card first.
- Edit selected text: drag to select the sentence you want changed, then ask. Claude can shorten it, make it friendlier, or answer a question about it.
- Remember the two-minute cap: dictation stops by itself after two minutes. Split a long email into paragraph-sized pieces.

### Tune the settings

- Change or turn off keys: in Settings > Desktop app > Quick write, pick another shortcut or set it to Off.
- Adjust Clean up dictation: leave it on if you prefer the tidied sentence; turn it off when you want every word as spoken.
- Fill Words to recognize: add up to 30 names and product names you use often. The list is sent the moment you press the key and helps recognition.
- Pick a model: choose the model that handles your requests on the same screen.
- Set the never-type list: list apps Claude should never type into. Password managers and banking apps are good candidates.

## Things to watch out for

Quick Write types into almost any app, but some places are off limits, and editing formatted text strips the formatting. The timing of what gets sent also has a 0.7-second detail worth knowing.

- **Where it doesn't work**

  It won't type into terminals, password managers, secure input fields, apps on your never-type list, or anything that isn't a text field. In a code editor, asking for more than one line brings up a Copy button instead of typing.

  Inside Claude Desktop it doesn't work in previews or embedded pages, and only dictation works in artifacts and incognito chats.

  In Google Docs, paste the text you want changed into the typing field yourself.

- **Formatting becomes plain text**

  When Claude replaces selected text, the result goes in as plain text. Links, bold, and other formatting are lost, so keep a copy before editing a formatted document.

- **Audio is sent after 0.7 seconds**

  Pressing the key sends up to 30 Words to recognize right away, and audio starts going out after 0.7 seconds. The audio includes people speaking nearby.

  Audio itself isn't stored, and neither is the raw dictated text unless Claude cleans it up or you ask Claude to work on it. Requests and cleaned-up dictations don't appear in chat history, but they do count toward usage limits.

- **Window text needs your permission**

  Quick Write doesn't take screenshots. With nothing selected, Claude may ask whether it can read the window's text, and Always covers every window of that app or every page on that site.

  It's designed not to read password fields, clipboard entries a password manager marked hidden, or private browser windows. On macOS and Windows it never reads claude.ai or claude.com pages in your browser, though text you selected there is still sent with the request.

  A window can contain other people's messages, and text on your screen can steer Claude. If a result looks off, decline to read that window or add the app to the never-type list.

- **No model training, with one exception**

  Quick Write requests and dictation aren't used to train models regardless of the "Help improve our AI models" setting. Only content flagged for safety review is handled differently, as described in the Privacy Center.

  Even if you delete a request, a record of the full request or cleaned-up dictation stays for a limited time. Pasted content and allowed window text are part of that record, and canceled requests may still be saved.

- **Platform limits**

  Linux Wayland isn't supported, so use an X11 session. macOS needs 14 or later. On managed computers Quick Write stays off until an admin enables it.

  Dictation in the 60 supported languages and voice mode in 50 languages are in beta outside English, so recognition can wobble. Check the preview for anything important.

## Q&A

Only the exceptions and troubleshooting steps not covered above.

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">I hold the key and speak, but nothing happens. What do I check first?</span></summary>
    <div class="qa-a"><p>Hold slightly longer without pressing other keys. Then check in order whether Dictate anywhere is on, whether the shortcut is set to Off, whether Claude has microphone access, and whether you're online.</p><p>If Quick write doesn't even appear in Settings, check whether your plan supports it, whether Claude Desktop is 19.28495.0 or later, and whether a managed device policy is blocking it.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">How is Quick Write different from Quick Entry, and which should I use?</span></summary>
    <div class="qa-a"><p>Quick Entry is Mac only and open on every plan. Double-tap Option to open a small box anywhere and start a new chat, and it adds screenshots, shared app windows, and Caps Lock dictation. Pick it when you want to ask Claude with the screen as context.</p><p>Quick Write doesn't open a chat; it types at the cursor in the app you're already in. It runs on macOS, Windows, and Linux X11 on Free through Ultra plans, not Team or Enterprise. Pick it when you're putting a sentence straight into an email or a messenger.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Where do I view, delete, or export saved dictations and requests?</span></summary>
    <div class="qa-a"><p>Go to Settings > Privacy > Your data > Quick write > Manage to see the list and delete items. The list keeps each request or cleaned-up dictation with its source text, response, date, kind of app, and kind of result. Clipboard content, images, and window text aren't stored there.</p><p>Settings > Privacy > Export data gives you a copy. Each request and cleaned-up dictation comes with its source text, response, date, kind of app, and kind of result. The export leaves out which model answered, clipboard content, window text, Words to recognize, and your account instructions.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Two Claude accounts on one computer share the same Quick Write settings. Why?</span></summary>
    <div class="qa-a"><p>The settings are saved on the computer, and Claude accounts inside the same computer user profile share them. Shortcuts, saved window-reading answers, and Words to recognize change together for both accounts.</p><p>If you want each account to keep its own keys and never-type list, sign in under a separate computer user account.</p></div>
  </details>
</div>
