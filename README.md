# StudyBuddy — AI Tutor Bot (Telegram)

StudyBuddy is an AI-powered tutoring bot that lives inside Telegram. Students message the bot directly to get notes summarized, concepts explained, or quizzed on a topic — with the bot remembering context across the conversation instead of treating each message as a one-off question.

Built for the AI & Automation Innovators Challenge (AAIC) — Stage 1.

## Problem It Solves

Students often have messy notes and no quick way to turn them into usable study material — summaries, explanations, or quizzes. StudyBuddy automates that process inside an app students already use daily (Telegram), with no separate app to install.

## How It Works

1. A student messages the bot on Telegram.
2. The workflow checks if it's a new user (`/start`) or a real question/notes.
3. New users get an instant welcome message explaining how to use the bot.
4. Everything else is sent to an AI Agent (Google Gemini) that has access to the student's last 10 exchanges (via Redis memory), so it can reference earlier topics naturally.
5. The AI replies following a strict tutor structure: acknowledgment → explanation (with analogies/bolded key terms) → a follow-up prompt.
6. If asked to quiz the student, it asks 3 questions and withholds answers until the student responds.
7. The reply is sanitized (length-checked against Telegram's character limit) before being sent back.

## Workflow Architecture
## Node-by-Node Breakdown

| Node | Type | Purpose |

| Telegram Trigger | `telegramTrigger` | Entry point — fires on every incoming Telegram message |
| Switch | `switch` | Routes `/start` vs. all other messages, using an "Extra Output" fallback |
| Edit Fields (welcome) | `set` | Returns a fixed welcome message for first-time users, no AI call needed |
| AI Agent | `@n8n/n8n-nodes-langchain.agent` | Core reasoning — tutoring logic, quiz generation, Socratic guidance |
| Google Gemini Chat Model | `lmChatGoogleGemini` | LLM powering the AI Agent (gemini-2.5-flash) |
| Redis Chat Memory | `memoryRedisChat` | Stores last 10 exchanges per user, keyed by Telegram chat ID |
| Edit Fields1 | `set` | Re-attaches chat ID after the AI Agent step |
| Code in JavaScript | `code` | Truncates AI output to stay under Telegram's 4096-char limit; guards against empty replies; extracts chat ID |
| Send a text message | `telegram` | Delivers the final reply to the correct Telegram chat |

## AI/Automation Features (4 total)

1. **Switch-based routing logic** — separates onboarding from real conversation
2. **Per-user conversational memory** — Redis-backed, scoped by chat ID
3. **AI Agent reasoning** — structured tutoring behavior via a detailed system prompt (Socratic method, quiz formatting, grounding rules)
4. **Output sanitization** — JavaScript Code node enforcing Telegram's character limits and handling edge cases

## Tech Stack

- **Automation platform:** n8n (self-hosted on Railway)
- **AI model:** Google Gemini (gemini-2.5-flash)
- **Memory store:** Redis
- **Messaging interface:** Telegram Bot API
- **Hosting:** Railway (persistent volume + n8n instance)

## Deployment

This workflow is self-hosted on Railway with a persistent volume mounted at `/home/node/.n8n` to preserve credentials and execution data across restarts. The workflow is active and listens for Telegram messages continuously.

## Setup / Import Instructions

1. Import `My_workflow.json` into your own n8n instance.
2. Add credentials for: Telegram Bot API, Google Gemini (PaLM) API, and Redis.
3. Activate the workflow.
4. Message your Telegram bot to test.

## Files in This Repository

- `My_workflow.json` — exported n8n workflow (full source/automation logic)
- `README.md` — this documentation

→ Switch (checks if message = "/start")
        ├─ [Match: /start] → Edit Fields (welcome message) → Send Telegram Message
        └─ [Fallback: anything else] → AI Agent
                                          ├─ Chat Model: Google Gemini (gemini-2.5-flash)
                                          ├─ Memory: Redis Chat Memory (10-message window, keyed by chat ID)
                                          → Edit Fields (attach chat ID)
                                          → Code Node (sanitize/format AI reply, enforce char limit)
                                          → Send Telegram Message
