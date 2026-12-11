# InnateOS for Claude

![InnateOS](.claude-plugin/icon.png)

InnateOS is the enterprise intelligence workspace for founders and leaders who build for excellence over extraction. It is made for growing practices and mission-driven businesses: law firms, wellness practitioners, regenerative and local businesses, and the agencies that serve them. This plugin connects Claude to your InnateOS account so you can run your enterprise from a conversation: Claude learns where your business is and where you want it to go, keeps that knowledge in InnateOS, drafts your goals and drafts campaigns across every social account and page you post from.

Anything that publishes, sends or moves money comes back to you in InnateOS for a yes. Claude prepares; you decide.

## What you can ask

- "Where does my business stand, and what should I do next?"
- "Set our goals for this quarter."
- "Find 10 customers like our best one."
- "Draft this week's posts for our LinkedIn and Instagram."
- "Write this month's newsletter."

## What's inside

- **The InnateOS connector** (remote MCP server at `https://innateos.app/mcp`, OAuth sign-in with your InnateOS email; no API key).
- **Skills**
  - `getting-started`: finds your enterprise, reads where it stands, names one next step.
  - `founder-interview`: a guided conversation about your goals, offers, customers, funnel and channels, saved to InnateOS so nobody asks twice.
  - `goals`: drafts a dated cycle of objectives with key results you can check off.
  - `campaigns`: drafts one post per account (several LinkedIn pages, Facebook Pages, Instagram accounts and more) and hands you the review links.
  - `find-customers`: builds a lead list of businesses like your best customer and adds them to your CRM for review.
  - `write-newsletter`: drafts a newsletter issue in your voice; it sends only after your yes.
- **Command** `/innateos:start`.

## Install

**Claude (web, desktop and mobile).** Add the connector: Settings → Connectors → Add custom connector → name `InnateOS`, URL `https://innateos.app/mcp`. Select Connect and sign in with the email you use for InnateOS. Once the plugin is listed in the Claude directory you can also add it from Customize → Plugins.

**Claude Code.**

```
/plugin marketplace add Earth-Care-Holdings/innateos-plugin
/plugin install innateos@innateos
```

Then run `/mcp`, choose `innateos` and sign in.

Already connected Earth Care Network? That connector keeps working. Your Earth Care Network sign-in is your InnateOS sign-in: same email, same enterprises.

## What the plugin sends and stores

- The skills are instructions for Claude; they run no code on your computer.
- Claude talks only to the InnateOS connector at `innateos.app`, and only when you ask it to do something. What it reads and writes there (your enterprise's context, goals, contacts, campaign drafts) is stored in your InnateOS account, the same data you see in the InnateOS app.
- Sign-in uses OAuth. You choose what Claude may do (read, draft, sell, refer, publish) on the consent screen, and you can disconnect at any time in your Claude connector settings.

## Support

Questions or problems: visit https://innateos.app/claude.

## License

MIT. See `LICENSE`.
