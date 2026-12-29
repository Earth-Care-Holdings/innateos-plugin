# InnateOS for your AI app

InnateOS is where an enterprise keeps what it knows, its goals, its people and its campaigns. This plugin connects the AI app you already use to your InnateOS account and teaches it to work the InnateOS way: **your agent prepares; you decide.** These skills never publish, send or spend. They save drafts and suggestions, and you finish the rest in InnateOS.

You need an InnateOS account on a plan that includes AI app connections: https://innateos.app

## Install

| App | What to do |
|--|--|
| **Claude** (web, desktop, phone) | Settings → Connectors → Add custom connector. Name `InnateOS`, URL `https://innateos.app/mcp`, then Connect |
| **Claude Code** | `/plugin marketplace add Earth-Care-Holdings/innateos-plugin`, then `/plugin install innateos@innateos`. Run `/mcp`, choose `innateos` and sign in |
| **Gemini CLI** | `gemini extensions install https://github.com/Earth-Care-Holdings/innateos-plugin`, then `/mcp auth innateos` |
| **Antigravity** | `agy plugin install https://github.com/Earth-Care-Holdings/innateos-plugin` |
| **Grok Build** | `grok plugin install https://github.com/Earth-Care-Holdings/innateos-plugin --trust` |
| **Hermes** | `hermes plugins install "Earth-Care-Holdings/innateos-plugin#portable" --enable`, then `hermes mcp add innateos --url https://innateos.app/mcp --auth oauth` to sign in |
| **Any app that takes a remote MCP server** | Add `https://innateos.app/mcp` and sign in |

Sign in with the email you use for InnateOS. There is no API key to copy.

Then say: **"Start with InnateOS."**

## What you can ask

- "Where does my business stand, and what should I do first this week?"
- "Bring what you know about my business into InnateOS."
- "Set our goals for the next 90 days."
- "Which customers are most like our best one?"
- "Draft this week's posts and show me before saving."

## Skills

| Skill | Use it to |
|--|--|
| `getting-started` | connect, find your enterprise and get one next step |
| `import-context` | bring in what another AI app or your notes already know, as suggestions with their source |
| `knowledge-graph` | see what InnateOS knows, with sources, and suggest facts |
| `projects-and-goals` | give a project a purpose, an objective and key results |
| `decide` | see what waits for your approval |
| `venture-plan` | work through a Disciplined Entrepreneurship plan with evidence |
| `leads-and-icp` | describe your ideal customer and find businesses that fit |
| `campaigns-and-drafts` | draft posts, emails, newsletters and event promotions |
| `funnels` | plan a funnel and draft its form and page (if your InnateOS has funnel tools; not every account does) |
| `websites-and-forms` | draft website pages and forms |
| `profile-events-and-shop` | read and prepare your public profile, events and shop |
| `weekly-review` | what moved, what waits and next week's few priorities |

In Claude Code, `/innateos:start` begins with the first one.

**Coming from version 1?** `founder-interview` is now part of `getting-started`, `goals` is `projects-and-goals`, `campaigns` and `write-newsletter` are `campaigns-and-drafts`, and `find-customers` is `leads-and-icp`. Your InnateOS data doesn't change.

## What is sent and stored

- The skills are instructions. They run no code on your computer.
- Your AI app talks to `innateos.app` when it uses an InnateOS tool. What it reads there goes to that app's model provider. What it writes is stored in your InnateOS account.
- We measure use, with PostHog, to fix problems and see which AI apps and models work well: which tool ran and which of its fields were filled in, whether it worked, how long it took, the app, the AI model if the app or agent names it and which of the two named it, and which account and enterprise. Not what you wrote or what the tool answered. Our server's own error logs can hold a line of an error or of feedback you send.
- Sign-in uses OAuth. You choose what the app may do. Leave Publish unticked if you don't want any app to be able to publish. You can disconnect at any time in that app's settings.

## Help

https://innateos.app/support · Privacy: https://innateos.app/privacy · Terms: https://innateos.app/terms

Published by Earth Care Holdings, Inc. MIT, see `LICENSE`.
