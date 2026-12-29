---
title: "Connecting Local AI to Obsidian with Ollama: Note Summaries, Questions, and Search Compared with Notion AI"
date: 2026-12-16 18:00:00 +0900
lang: en
translation_key: obsidian-local-ai
permalink: /en/posts/obsidian-local-ai/
description: "Connect Ollama and an embedding model to Obsidian to summarize notes and query your whole vault with no external transfer, compared with Notion AI."
image:
  path: /assets/img/posts/2026-12-16-obsidian-local-ai-cover.jpg
  alt: "Editorial illustration of a stack of notes, a violet crystal, a chip, and a chat window connected inside one panel, with the line to the outside cloud cut."
toc: true
pin: false
hidden: true
---

To summarize your notes and ask questions with AI without sending them to an external server, attach Ollama (the runtime that runs language models on your own computer) to Obsidian. Your notes and the model both stay inside your PC.

| Item | Notion AI | Obsidian + Ollama |
| --- | --- | --- |
| Where notes live | Cloud workspace | Vault on your PC |
| Where AI runs | External model server | Your computer's GPU |
| Data transfer | Sent with each request | No external transfer |
| Search index | Cloud vector DB | Local embedding index |
| Setup effort | Ready once you sign up | Requires plugin configuration |
| Without internet | Unusable | Summaries and queries work |
| Mobile | Directly in the app | Needs a connection to your PC server |

Notion AI builds an index of your workspace pages. When a question arrives, it uses embeddings (turning a sentence's meaning into numeric coordinates) to shortlist the closest pages and hands them to an external large language model. Your data leaves for the cloud. Notion's official documentation says it does not use your data for training by default, and that on Free, Plus, and Business plans the AI provider retains data for 30 days or less before deleting it. Ollama, by contrast, by default accepts requests only on port 11434 on `127.0.0.1` (the number a computer uses to tell programs apart). Local requests carry no API key. Prompts and responses never go back to ollama.com, and `OLLAMA_NO_CLOUD=1` turns off its cloud features too. Notion AI is convenient as well. But if data control is your priority, local is the answer.

## What it can do

You can summarize diaries, lecture notes, and work memos without sending them out, ask questions across your whole vault, and connect scattered records — all inside the Obsidian window. Nothing leaves your machine. Obsidian is an app that keeps Markdown files in your own folders, and everything in a vault (the note folder Obsidian reads) lives only on your disk. It works with the internet unplugged. Ollama runs a local LLM (a language model running directly on your machine) on this PC's CPU or GPU, so you can handle sensitive memos without an external API.

Questions across notes work through RAG (retrieval-augmented generation — first finding note fragments related to the question and attaching them as evidence for the answer). Notes are split into chunks and indexed as embeddings; when a question comes in, the closest fragments are picked and passed to the model. The index file also stays only on your PC.

The community directory's flagship is Local LLM Hub. This plugin connects to a local server like Ollama and bundles local embedding RAG, file encryption, edit history, and workflow automation. Chat history is saved as Markdown files inside the vault, and the RAG index stays in a local working folder. In chat you can call notes with `@` mentions and attach PDF text layers and images to continue with follow-up questions. For sidebar chat, pick Ollama Notes Chat. You choose the context among the current note, the selection, linked notes, a folder, or vault search fragments, and open the original through the `[[Note#Heading]]` citations in the answer. The lighter Ollama plugin for polishing sentences stopped getting updates three years ago.

In the morning, summarize the diary and lecture notes and paste them into your daily note; before an exam, search the course folder with RAG and follow concepts with citations.

## Step-by-step: how to set it up

Go in this order — install Ollama, download a model, connect the Obsidian plugin, build the embedding index — and you can be querying your notes within a day.

### Install Ollama and download a model

First, stand up the model server on your PC.

- Download the Ollama installer for your OS from `ollama.com/download` and install it
- On Linux type `ollama serve` in a terminal; on macOS and Windows open the app to start the server
- Download your first model, 7.2 GB, with `ollama pull gemma4:e2b`
- Check whether the GPU is in use with `ollama ps`
- Download the 274 MB embedding-only model with `ollama pull nomic-embed-text`
- Put `disable_ollama_cloud: true` in `~/.ollama/server.json` or set `OLLAMA_NO_CLOUD=1`, then restart to turn off cloud features

The local server address comes up as `http://localhost:11434`. Local requests need no API key. The base API is `http://localhost:11434/api`, and apps that follow the OpenAI spec should point at `http://localhost:11434/v1` instead. If VRAM runs short, it falls back to system RAM but slows down. `gemma4:e2b`, which Ollama's official docs recommend as a first model, suggests 8 GB of VRAM (graphics memory) or Mac unified memory.

### Attach the local AI plugins in Obsidian

Obsidian starts in Restricted Mode, so you have to turn on community plugins before you can install any.

- Open Community plugins in Settings and click Turn on community plugins
- Search for, install, and enable `Local LLM Hub` under Browse
- If you prefer chatting with your notes in the right sidebar, install `Ollama Notes Chat`
- To add web search, install `Local Ollama with Web Search`
- Enter the Ollama address `http://localhost:11434` and click Test to confirm the connection

`Ollama Notes Chat` connects when you put the local address in Base URL and click Test and it reports `Connected — N models available`. `Local LLM Hub` also connects to LM Studio, vLLM, and AnythingLLM besides Ollama.

### Connect the embedding model and build the RAG index

Once the RAG index exists, questions across the whole vault open up, and it stays current even as notes change.

- In the plugin settings under Retrieval or RAG, pick `nomic-embed-text` as the embedding model
- Click `Reindex vault` or build the index with the `rag-sync` node
- Set the search scope or indexed folders to exclude sensitive notes
- Use Hybrid search in `Local LLM Hub` to combine BM25 with vector search

The index is saved at `.obsidian/plugins/ollama-notes-chat/index.json`. If you change the embedding model the index is invalidated, and questions must use the same model.

### Run note summaries and vault queries

With the index built, handle note summaries and vault queries right in the chat pane and check the original through the citation links in the answer.

- Click the chat icon to open the chat in the right sidebar
- Open the note to summarize or select a sentence, and choose the current note, selection, or linked notes as context
- For a vault-wide question, switch the context to Retrieved passages and type your question
- Open the original via the `[[Note#Heading]]` citation link under the answer
- Save the conversation as a Markdown file or paste the answer at the cursor in the current note
- In `Local LLM Hub`, call notes with `@` mentions and, if needed, limit Vault tools to Read only
- Check with `ollama ps` whether the model is still on the GPU, and clear memory with `ollama stop`

Context modes run from the current note, selection, one-hop linked notes, a folder, vault search fragments, or no context. Slash commands handle summary, expansion, and polishing.

### Automate summaries and indexing with workflows

If you don't want to click a button every time, sync the index on startup with an event trigger in `Local LLM Hub`.

- In the Workflow tab, add a `rag-sync` node to a new workflow
- Under Event triggers, turn on Startup or file create, modify, and rename
- Check inputs, outputs, and elapsed time in History

There are 23 kinds of workflow nodes, including a RAG sync node. Triggering on note changes keeps the index from lagging, and the run history lets you fix a failed step.

## Things to watch out for

Local AI keeps data in, but it takes on PC resources, the model's Korean ability, and cross-device sync constraints. The bigger the model, the sooner memory runs out. Ollama's official docs suggest 8 GB VRAM for `gemma4:e2b` and set context length (how much text is read at once) at 4k under 24 GiB of VRAM, 32k for 24–48 GiB, and 256k above 48 GiB. Raising it with `OLLAMA_CONTEXT_LENGTH` or `num_ctx` costs more memory. A model stays in memory for five minutes by default; check with `ollama ps` whether it says `100% GPU` or `100% CPU`. When you're done, clear it with `ollama stop`.

Don't pick a Korean-language model on name or size alone. Community plugin notes say 7B and 8B models hallucinate more than 12B ones, and `Local LLM Hub` names Qwen, Llama 3.1, and Mistral as tool-calling models. Test with real lecture notes and Korean queries before choosing, and use the same embedding model for indexing and for questions.

Even if you use Obsidian on your phone, the Ollama model stays on your PC. Notes are stored as Markdown on the device and synced with Obsidian Sync or Git. `Ollama Notes Chat` and the Ollama plugin are desktop-only; only Local Ollama with Web Search supports mobile. To use your PC's Ollama from another device on the same Wi-Fi, set `OLLAMA_HOST=0.0.0.0:11434` and `OLLAMA_ORIGINS=app://obsidian.md`, then restart. `OLLAMA_ORIGINS=*` is a loose restriction. On a PC exposed to the LAN, allow only `app://obsidian.md` and never expose an unauthenticated server to the internet through a tunnel. Model files don't sync, so other devices need their own server and index setup. If you only use mobile, save summaries as notes and let them sync.

Weigh community plugin security too. Obsidian's official security docs warn that plugins can't be limited to fine-grained permissions, so they can access files, connect to the internet, and install programs. Even with automated checks and a Scorecard, read the internet-access item yourself. The web search plugin sends queries to DuckDuckGo. For sensitive notes, turn off web search and narrow the scope with `OLLAMA_NO_CLOUD=1` and Read-only vault tools. Notion AI's official docs confirm no training by default, retention of 30 days or less, and TLS 1.2 or higher encryption. If collaboration across devices matters, pick the cloud; if control over where your notes live matters, pick local.
