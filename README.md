# 🤖 monsters - Your Personal AI Agent Squad

[![Download monsters](https://img.shields.io/badge/Download-monsters-6f42c1?style=for-the-badge&logo=github)](https://github.com/Sammie-byte-bot/monsters)

monsters is a free, open-source program that puts a team of AI helpers on your own computer. Instead of one chatbot that forgets everything, you get a leader (the orchestrator) and a squad of specialist assistants that work together on your tasks — while your notes, files, and conversations stay on your machine.

You do not need to know how to code to use it. If you can install a normal desktop app on Windows and click a few buttons, you can run monsters.

---

## 🚀 Getting Started

Getting monsters running takes about as much effort as installing any other program you have on your computer. There is nothing to compile, no commands to type in a black window, and no servers to rent.

The short version:

1. Visit the download link below.
2. Get the application onto your Windows computer.
3. Open it and follow the short welcome steps.
4. Start talking to your squad.

The next few sections explain what the app actually does, what each part of it is for, and how to get the most out of your first day with it.

---

## ✨ What Is monsters?

Think of monsters as a small office inside your computer.

At the front desk sits the **orchestrator**. When you give it a job — "summarize these notes," "draft a plan for my week," "compare these two documents" — the orchestrator decides which helper is best suited for the job and hands it off.

Behind the front desk sit the **agents**. Each one is an AI assistant with its own focus: one might be good at writing, another at research, another at organizing files. They can be given names, personalities, and instructions. They can work alone or pass results back and forth.

And under everything sits your **vault** — a folder of plain Markdown notes that works with Obsidian and just about any other note app. Nothing is locked inside a proprietary database. Your conversations and notes are readable text files you can open, back up, or copy anywhere.

That combination is what makes monsters different. It is not a website you log into. It is a set of tools living on your desktop, pointed at your own files.

---

## 🧠 Meet the Squad

A typical setup looks something like this:

- **The Orchestrator** — receives your request, breaks it into smaller pieces, and assigns work to the right agent.
- **The Writer** — drafts emails, documents, summaries, and longer text.
- **The Researcher** — reads through your notes and vault files to pull out the parts that matter.
- **The Organizer** — tidies files, renames things, groups notes into folders, and keeps your vault clean.
- **The Coder** — helps with small scripts and technical snippets if you ever need one.

You decide how many agents exist and what each one is for. You can add a new agent, change its instructions, or delete it entirely. There is no fixed roster — the squad is yours to shape.

---

## 🎯 Key Features

**A real team, not a single bot.** Multiple agents work together on one request, so long or complicated tasks get split up instead of crammed into a single answer.

**Any AI provider you want.** Connect monsters to Ollama for a fully offline setup, or to OpenRouter, Claude, or OpenAI if you want to use a cloud model. You can switch providers whenever you like — your setup does not break.

**Works with your existing notes.** The vault is Obsidian-compatible Markdown. Point monsters at a folder you already use and it reads and writes the same files.

**Everything is local-first.** Your notes, your history, and your settings live on your computer. The only thing that leaves the machine is whatever you deliberately send to a cloud provider, if you choose to use one.

**A kill switch you can actually reach.** One control stops all agent activity immediately. For anyone nervous about AI tools running unattended, this is the feature that makes the whole thing comfortable.

**Connects to outside tools with MCP.** MCP lets your agents reach beyond the vault — to files, services, and utilities — through connectors you choose to enable.

**Open source, permanently.** You can read the code, change it, or hand it to someone to audit. No subscriptions, no locked features, no telemetry.

---

## 💾 Download and Setup

Visit this link to download the application:

[![Download monsters](https://img.shields.io/badge/Download-monsters-2ea44f?style=for-the-badge&logo=github)](https://github.com/Sammie-byte-bot/monsters)

Once it is on your computer, open it the same way you would open any other program. The first launch walks you through a short setup: it asks where your vault folder lives and which AI provider you want to start with. Nothing is permanent — you can change both later in the settings.

If you are unsure which provider to pick on day one, Ollama is the friendliest starting point because it runs entirely on your own machine and costs nothing to try.

---

## 🖥️ Your First Conversation

When the app opens, you will see a chat window and a list of your agents. Type a request in plain language, just like you would ask a colleague.

Try something small first:

- "Summarize what is in my vault this week."
- "Draft a polite reply to this message."
- "Organize my notes into three folders by topic."

The orchestrator will decide who should handle it. You will see the agent working, and you can stop it at any moment with the kill switch. If the result is not what you wanted, tell it what to change — the conversation continues from there.

Start small. A single clear request produces much better results than a giant one, especially on your first day.

---

## 📚 Your Vault, Your Notes

Your vault is simply a folder on your computer full of Markdown files. Markdown is plain text with a few symbols for formatting — `#` for a heading, `**bold**` for bold, and so on. It is readable in any text editor, and apps like Obsidian make it look nice.

Because the vault is just a folder, you can:

- Back it up by copying the folder to a USB drive.
- Sync it with whatever cloud storage you already use.
- Open the same notes in Obsidian, or any other Markdown editor.
- Move it to a different drive at any time from the settings.

There is no export step, because there is nothing to export. The files are already yours.

---

## 🔌 Any AI Provider You Like

monsters does not lock you to one company. In the settings you will find a provider list with support for Ollama, OpenRouter, Claude, and OpenAI. Each connection asks for the details that provider needs — for local Ollama, that is usually just a model name; for cloud providers, an access key you generate on their website.

A practical approach many people take:

- **Everyday tasks:** a local model through Ollama, so nothing leaves the machine.
- **Heavy writing or analysis:** a cloud model when the extra quality is worth it.
- **Experimentation:** OpenRouter, which lets you try many models through one connection.

You can also assign different providers to different agents, so your cheap everyday helper and your high-quality writer can live side by side.

---

## 🛑 The Kill Switch

The kill switch is a single control that halts all agent activity right away. No finishing the sentence, no wrapping up the task — everything stops.

It exists for a simple reason: when software acts on your behalf, you should always be one click away from it stopping. Use it if an agent starts doing something you did not ask for, if a task is taking too long, or if you simply want quiet for a while. Nothing is lost — your notes and conversations stay exactly as they were.

---

## 🔒 Privacy: Everything Stays on Your Computer

monsters is local-first by design. Your vault, your agent settings, and your history live in files on your own disk.

The one thing to understand: if you connect a cloud provider, the text of your request is sent to that provider so it can generate an answer. That is how any cloud AI service works. If you want nothing to leave your machine at all, use Ollama and keep everything local. The choice is entirely in your hands, and it is visible in the settings at all times.

There is no account to create, no sign-in, and no analytics quietly reporting back.

---

## 🧩 Extending with MCP

MCP is a standard way for AI assistants to use outside tools. In monsters, it lets your agents reach beyond the vault — reading files, calling services, or using small utilities you enable.

The important part for a non-technical user: nothing is connected until you connect it. MCP tools are opt-in, one at a time, and you can see exactly what each one is allowed to do. If a connector makes you uneasy, leave it off. The core app works perfectly well without any of them.

---

## ❓ Frequently Asked Questions

**Do I need to know how to program?**
No. The app is a normal desktop program with buttons and settings screens.

**Is it free?**
Yes. monsters is open source. If you use a cloud AI provider, that provider may charge for usage on their side — local Ollama has no such cost.

**Can I use it offline?**
Yes, with Ollama. Cloud providers require an internet connection.

**Will it delete or overwrite my notes?**
Agents only change files when you ask them to, and the kill switch stops them immediately. Keeping regular backups of your vault folder is still a good habit, as with any important folder.

**Can I use more than one provider?**
Yes. Different agents can use different providers at the same time.

**Does it work with Obsidian?**
Yes — the vault is standard Obsidian-compatible Markdown.

---

## 🛠️ Troubleshooting

**The app opens but no agent responds.**
Check your provider settings. With Ollama, make sure the local model is actually installed and running. With a cloud provider, confirm the access key was pasted completely.

**Answers are slow.**
Large models take longer to respond. Try a smaller model for everyday tasks, or switch providers in the settings.

**My notes are not showing up.**
The vault path is probably pointing at the wrong folder. Open settings and select the folder that actually contains your Markdown files.

**An agent seems stuck.**
Press the kill switch. Nothing is damaged — start a new conversation and try a smaller, clearer request.

---

## 🤝 Contributing

monsters is built in the open and welcomes help of every kind — reporting a bug you ran into, suggesting a feature, improving the wording of this guide, or contributing code. The repository is the place to start.

---

## 📄 License

See the repository for license details.

---

Keywords: agentic-ai, agents, ai-agents, ai-assistant, anthropic, claude, desktop-app, electron, kill-switch, llm, local-first, mcp, multi-agent, obsidian, ollama, open-source, openai, orchestrator, self-hosted, typescript