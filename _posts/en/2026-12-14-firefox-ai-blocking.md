---
title: "How to Block AI Features and AI Slop in Firefox: From AI Controls to uBlock Origin Filter Lists"
date: 2026-12-14 18:00:00 +0900
lang: en
translation_key: firefox-ai-blocking
permalink: /en/posts/firefox-ai-blocking/
description: "A practical walkthrough for switching off Firefox's built-in AI features with the AI Controls panel added in version 148, and for filtering Google AI Overviews and AI-riddled image results with two uBlock Origin filter lists, along with the caveats to know first."
image:
  path: /assets/img/posts/2026-12-14-firefox-ai-blocking-cover.jpg
  alt: "Illustration of a fox watching a shield sift through a stack of cards beside a laptop"
toc: true
pin: false
hidden: true
---

Open your browser and a summarize button is the first thing that catches your eye; run a search and a pile of AI summary you never asked for sits at the top. Plenty of people noticed it, didn't know where the switch was, and simply scrolled past. Firefox has shipped a single switch that turns off its AI features wholesale since version 148, released in February 2026, and the AI slop outside the browser — low-quality AI-generated content you run into in search and while browsing — can be covered separately with uBlock Origin filter lists.

| | Firefox AI Controls | uBlock Origin filter lists |
| --- | --- | --- |
| What it blocks | AI built into the browser | AI elements on web pages |
| Where to turn it on | One settings screen | Extension dashboard |
| New features | Blocked automatically | Needs list updates |
| False positives | Almost none | Sites can break |
| Mobile support | Android supported | Android only |

## What changed

The short version: you no longer have to dig through about:config, Firefox's hidden settings page, to turn AI features off. Before version 148 you had to find entries like `browser.ml.enable` one by one and change them to false. Now the AI Controls panel in Settings does that work for you.

Open the panel and the switch at the very top is "Block AI features." Turn it on and the AI features that exist now and any that get added later are blocked together, and the pop-ups recommending features stop appearing as well. These are the items version 148 brought under one roof:

- Website translation: translates a page into your preferred language using generative AI
- PDF image alt text: reads an image and suggests a description sentence
- AI tab groups: looks at tab titles and suggests group names and which tabs to group together
- Link preview key points: summarizes the start of a page when you long-press a link
- Sidebar AI chatbot: opens chatbots such as ChatGPT, Gemini, and Copilot in the sidebar

Later versions added voice recognition and Smart Window (a screen where AI tidies up and summarizes your open tabs) to the managed list. Each item's dropdown has three choices. Available means the feature is visible and usable; Enabled means you turned it on yourself; Blocked means the feature is hidden and can't be used. Picking Blocked also deletes any on-device AI model already downloaded.

There is one point worth flagging. As the name suggests, this switch deals only with generative AI. The classification, ranking, and personalization techniques Firefox has used for years are out of scope, so Firefox Suggest, sponsored tiles, recommended stories, and experiment enrollment stay as they are. Mozilla's support documentation says as much. So if you thought you had "turned all the AI off" and suggested searches keep showing up in the address bar, that isn't AI Controls — you have to turn off those features in their individual settings.

Mobile follows the same pattern. Firefox for Android has offered AI Controls since version 151, released on May 19, 2026. The items differ from desktop, though: on Android the managed set is shake to summarize, translation, voice search, and AI-related notifications and experiments.

## Step-by-step: how to block it in practice

The order starts inside the browser. First turn off the AI features Firefox itself makes, then cover the web-page side with uBlock Origin. The inner switch carries almost no risk of false positives, so it is worth doing first.

### Turning off Firefox's own AI features

1. Check your current version
2. Open Settings and choose AI Controls in the left-hand list
3. Turn on the "Block AI features" switch at the top
4. Use the dropdowns to bring back only the items you want to keep
5. For fine-tuning, set individual items to blocked in `about:config`
6. Reopen the settings screen and confirm the Blocked label is still there
7. On Android, open AI Controls from the three-dot menu

You can see your version by typing `about:support` in the address bar, or on the General screen in Settings. On version 148 or higher, AI Controls is in the left-hand list; below that, updating comes first. Turning the switch on blocks existing features and future additions together, and the pop-ups introducing new features disappear along with them.

You don't need to turn off everything. If you want to keep only translation, set the translation item's dropdown back to Available. The switch can stay on while you revive individual items. The sidebar chatbot also has a field for choosing which provider it uses.

The parts that are awkward to change on the settings screen can be handled directly in `about:config` by touching string entries. The approach is to set entries like `browser.ai.control.sidebarChatbot` or `browser.ai.control.smartTabGroups` to blocked. Mozilla's administrator documentation lays out which item connects to which preference. The sidebar chatbot moves together with `browser.ml.chat.enabled`, translation with `browser.translations.enable`, PDF alt text with `pdfjs.enableAltText`, link previews with `browser.ml.linkPreview.enabled`, and tab groups with `browser.tabs.groups.smart.userEnabled`.

To confirm, reopen the settings screen and check whether the Blocked label stays. Also check whether the chatbot icon is gone from the toolbar or the sidebar. On Android, open AI Controls in Settings, turn on the switch, and pass the confirmation window, and you're done.

One constraint gets in the way here. A device issued by a company or school may have this entry locked by an administrator policy. Mozilla's administrator documentation has a separate AI Controls policy and lets each item be locked. If the switch won't budge on the settings screen, it is more likely a policy than a browser problem.

### Filtering AI slop with uBlock Origin

Browser settings can't block the AI overviews in search results or the AI buttons inside sites. That side belongs to uBlock Origin and AI filter lists. A filter list is a bundle of rules that hide certain elements on the screen or block certain requests, so it runs at the web-page level, not inside the browser.

Start with Firefox. The uBlock Origin developer documentation notes that it works best on Firefox, and the extension came down from the Chrome Web Store on August 31, 2026. uBlock Origin Lite, the one used on Chrome, is missing features such as regular expression filters and response body replacement, so even with the same lists attached the results can differ.

1. Install uBlock Origin from the Firefox Add-ons site
2. Click the gear on the toolbar icon to open the dashboard
3. Go to the Filter lists tab
4. Expand Import at the bottom of the screen
5. Paste the two list addresses, one per line, and click Apply changes
6. Click the clock icon next to the lists to run an update now
7. Check the results with a Google search and a YouTube video

```
https://raw.githubusercontent.com/laylavish/uBlockOrigin-HUGE-AI-Blocklist/main/list.txt
https://raw.githubusercontent.com/Stevoisiak/Stevos-AI-Blocklist/refs/heads/main/GenAI-Blocklist.txt
```

The first is a list of roughly 1,000 sites where AI images have been posted, hand-picked by people. It is focused on cleaning up Google, DuckDuckGo, and Bing image search, and its CC0 license lets you use it freely. The second is a list that hides AI elements inside sites. Google Search's AI Overviews and AI Mode tab, YouTube's summaries and auto-dubbing, the Copilot buttons in GitHub and Bing, the AI-labelled images on Pixiv and DeviantArt, Amazon review summaries, Reddit's AI answers, and the Grok button on X are some of what it catches.

After you add them, the lists refresh automatically once a day. When you want a fresh list in a hurry, click Update now next to the clock icon once more.

If an element that isn't on any list remains, you can erase it yourself with the element picker. Click the uBlock Origin icon, turn on the eyedropper-shaped button, and click the part you want gone; candidate filters appear. Narrow the scope while checking the preview, then click Create to save it to My filters. The lightning-bolt zapper beside it is a temporary removal that comes back when you refresh, so use the picker when you want something to stay hidden.

[Add a two-line note here about what you tried yourself]

If nothing changes after you attach the lists, it may be because your browser has been open for a long time. The method the list maintainers give is to close all windows, wait a few seconds, and open them again. If it still looks the same, clear the cache and check in a new tab.

## Things to watch out for

Filters can't tell whether something was "written by AI." They only erase domains and on-screen elements, so it matters to know what you are filtering and what you are keeping. These are the sticking points in practice.

- The AI image list is filled in by hand. Sites are checked one by one and added, so a newly appeared site may not be on the list yet. Conversely, a site that used to have AI images but doesn't now can still be filtered.
- Strict lists break sites. The second list above keeps additional lists called Extra and URLs on the side; it is a list you use while accepting side effects such as a support chatbot getting blocked so you can't reach a human agent, or a video screen refreshing once. Adding those only when needed is safer.
- Lists can clash with each other. When two lists touch the same element, a blank space can be left above search results. The second list's repository even carries exception filters that resolve conflicts with the first list.
- Some filters run code on the page. For security, uBlock Origin blocks these trusted filters by default, and you have to put the list address into `trustedListPrefixes` in advanced settings for them to work. Don't open this setting for lists whose origin you don't know.
- When a site breaks, turn uBlock Origin off for just that site for a moment, or bring back a single rule with an exception filter (`#@#`). The log window in the dashboard shows which rule is the problem.
- An area AI Controls doesn't touch remains. Firefox Suggest, sponsored tiles, recommended stories, and experiment enrollment are not generative AI features, so they stay. To tidy those up you have to look at each feature's own settings.
- Mobile splits by environment. Firefox for Android can use uBlock Origin as is, but iPhone and iPad have no uBlock Origin, so the substitute is subscribing in uBlacklist to the uBlacklist-format address of the same list.
- Smart Window is rolling out in stages by region. The US and Canada got it from version 150, France from version 155, so it may not show up in Korea yet. When it appears later, an item will show up in the AI Controls list, and you can block it there.

## Wrapping up

Turning off AI features now takes a couple of trips through settings. Turn on the AI Controls switch in Firefox settings and attach the two AI filter lists in uBlock Origin, and both the inside of the browser and the web pages are tidy.

The filter side, though, is a tool that keeps asking for a hand. When a site's structure changes the rules miss, and when a list updates you may need an exception filter. That is why it lasts longer to start with only the two base lists and add elements one at a time with the element picker when something actually gets in your way. Once the browser goes quiet, there is almost nothing left to worry about.
