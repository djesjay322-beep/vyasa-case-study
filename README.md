# Vyasa: a free AI mentor for UPSC aspirants

Live on Telegram: [t.me/thevyasa_bot](https://t.me/thevyasa_bot)

Vyasa is a Telegram bot I built and run for UPSC (Civil Services) students. It is free for everyone. About 80 students have used it.

## What it does

- Answers UPSC questions in chat, using an LLM and study notes.
- Remembers recent context per student (last 5 turns used for answers, 100 turns of history kept, separated by chat ID).
- Grades handwritten answers from a photo: marks out of 10, strengths, gaps and a model outline. Several photos sent together are treated as one answer.
- Understands voice notes (speech-to-text).
- Looks up current information on the web when a question needs it, and says when it cannot verify.
- Runs mock tests with skip and resume, from a bank of 870 practice questions, plus a main menu, current affairs and daily podcast episodes.

## Architecture

![Simplified architecture](flow.png)

- **Orchestration:** one large n8n workflow (296 nodes) handles routing, menus, chat, tests, grading and replies.
- **Models:** an LLM for answers and chat, a vision-capable free model for photo grading, embeddings for notes search, free speech-to-text for voice.
- **Data:** PostgreSQL for conversation history.
- **Hosting:** a small VPS behind a web proxy.
- **Ops:** a separate watchdog bot sends failure alerts to me, not to students.

## What I learned

- Very large n8n workflows are hard to edit safely. I make changes through the n8n API, keep a backup before each change, and test on a copy first.
- Real users find bugs fast. Fixes so far include photo albums (grouped into one query, longer timeout) and removing duplicate "thinking" messages.
- Keys and tokens never go in workflows or repos.

## How it was built

I build with AI coding tools and n8n. I write the requirements, direct the tools, test the results and operate the bot in production.

This repo contains no keys, tokens, student data or workflow exports.
