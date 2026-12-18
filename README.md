# Mora AI plugins and skills

Mora AI's plugins and skills for Claude, Codex, Cursor and other AI tools: your brand, the ad library and your Meta,
Google and LinkedIn results, plus a free ad audit that needs no account.

Each plugin has its own repository. This one is the front door: it lists every plugin, so you add one
marketplace in Claude and install what you need. Other tools install the skills straight from each plugin's
repository with `npx skills add` (the lines are below).

| Plugin                                                                                   | What it does                                                                                                                                                                 | Needs                                       |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| [`mora`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/tree/main)         | Your Mora brand, the ad library, your posts and your Meta, Google and LinkedIn results. Drafts ads and posts, and schedules Instagram and LinkedIn posts you approve in Mora | A Mora account (the free plan works)        |
| [`mora-paid-ads`](https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin) | Only the paid reports: how your Meta, Google and LinkedIn ads did against the period before, per channel and per currency. Every tool reads                                  | A Mora account with an ad account connected |
| [`open-ad-audit`](https://github.com/Mora-AI-Content-Studio/open-ad-audit)               | A free audit of any brand's ads from the Meta Ad Library: what has run longest, the gaps against competitors, a ranked fix list and three briefs                             | Nothing: no account, no API key             |

Pick `mora` or `mora-paid-ads`, not both. `mora` already includes every paid report, and each signs in to Mora
separately. Running posts and paid ads? Install `mora`.

## Install

### Claude Code

Add the marketplace once, then install the plugins you want:

```
/plugin marketplace add Mora-AI-Content-Studio/mora-plugins
/plugin install mora@mora-ai
/plugin install open-ad-audit@mora-ai
```

Swap the second line for `/plugin install mora-paid-ads@mora-ai` if you only want paid reporting. From a terminal,
use `claude plugin marketplace add` and `claude plugin install` with the same arguments. The first time Claude uses
Mora, your browser opens Mora's sign-in: tick the workspaces Claude may read and select **Allow**.

### Claude on the web, Desktop and Cowork

Open **Customize** > **Plugins** > **Add** > **Add marketplace**, paste `Mora-AI-Content-Studio/mora-plugins`, add the
plugins you want, then select **Connect** under **Connectors**. Mora is also in
[Claude's plugin directory](https://claude.ai/customize/plugins/id/a747d7f7-be72-4606-94ca-3ffc6e9e8ffe%40anthropic-plugin-directory?via=directory),
which updates after Claude reviews each version. Keep one copy of Mora, not both.

### Codex

```bash
codex plugin marketplace add Mora-AI-Content-Studio/mora-claude-plugin --ref main
codex plugin add mora@mora
codex mcp login mora --scopes mora.read
```

To let Codex save a board draft, log in with `--scopes mora.read,mora.write.drafts`. For the free ad audit in Codex,
use the `npx skills` line below with `-a codex`.

### Cursor, GitHub Copilot, Gemini CLI and other agents

The [skills installer](https://github.com/vercel-labs/skills) copies skills into any of 70+ agents. Install every
skill in a plugin, or one with `--skill`:

```bash
npx skills add Mora-AI-Content-Studio/open-ad-audit
npx skills add https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/tree/main
npx skills add https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/tree/main --skill weekly-briefing
```

The installer finds the agents on your machine. To choose, pass `-a` with each one (`-a cursor -a codex`).

The audit needs nothing else. Mora's skills work through Mora's connection, which the installer does not add: add a
remote MCP server named `mora` in your agent with the address below, and sign in when it asks.

### ChatGPT, Grok and any other MCP client

Add a connector with this address. Your browser opens Mora's sign-in, and no API key is pasted anywhere.

```
https://app.mora-marketer.com/api/mcp
```

Steps per app: [ChatGPT and Codex](https://www.mora-marketer.com/help/ai-assistants/connect-chatgpt-to-mora),
[Claude](https://www.mora-marketer.com/help/ai-assistants/connect-claude-to-mora),
[Grok](https://www.mora-marketer.com/help/ai-assistants/connect-grok-bot).

## Skills

### `mora`

In Claude Code, run each as `/mora:<skill>`. In Codex, type `$<skill>`.

| Skill                                                                                                                                                     | What it does                                                               |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| [`mora-mcp-setup`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/blob/main/skills/mora-mcp-setup/SKILL.md)                                 | First connection, a first report and what to ask                           |
| [`ad-library-research`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/blob/main/skills/ad-library-research/SKILL.md)                       | What a brand or niche runs now, its hooks and offers, and a board of picks |
| [`ad-account-check`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/blob/main/skills/ad-account-check/SKILL.md)                             | Account health, tired ads and what carries a campaign                      |
| [`daily-check`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/blob/main/skills/daily-check/SKILL.md)                                       | Yesterday against the week, stopped delivery, possible tracking breaks     |
| [`budget-pacing`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/blob/main/skills/budget-pacing/SKILL.md)                                   | Month-to-date spend against budget, and the month-end forecast             |
| [`weekly-briefing`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/blob/main/skills/weekly-briefing/SKILL.md)                               | The one thing to fix this week, what's working, what to ignore             |
| [`client-portfolio`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/blob/main/skills/client-portfolio/SKILL.md)                             | One row per client workspace, with the ones that need attention            |
| [`search-terms-review`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/blob/main/skills/search-terms-review/SKILL.md)                       | Google search terms, and the ones worth a look as negatives                |
| [`tracking-and-landing-check`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/blob/main/skills/tracking-and-landing-check/SKILL.md)         | Pixels and tags, conversion setup, and whether a landing page backs the ad |
| [`marketing-performance-overview`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/blob/main/skills/marketing-performance-overview/SKILL.md) | Organic and paid, per channel, never blended                               |
| [`content-performance-audit`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/blob/main/skills/content-performance-audit/SKILL.md)           | Which posts worked and what to post next                                   |
| [`content-gap-check`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/blob/main/skills/content-gap-check/SKILL.md)                           | What was planned against what went out                                     |
| [`brand-brief`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/blob/main/skills/brand-brief/SKILL.md)                                       | A brand and catalogue summary to share                                     |
| [`paid-ad-copy`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/blob/main/skills/paid-ad-copy/SKILL.md)                                     | Copy, hook variants and a test plan, checked against your brand            |
| [`campaign-plan`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/blob/main/skills/campaign-plan/SKILL.md)                                   | A plan from what you already have, saved to a board when you ask           |
| [`linkedin-b2b-campaign-plan`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/blob/main/skills/linkedin-b2b-campaign-plan/SKILL.md)         | Audience, sizing, format and measurement                                   |

### `mora-paid-ads`

In Claude Code, run each as `/mora-paid-ads:<skill>`.

| Skill                                                                                                                                                           | What it does                                                      |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| [`mora-paid-setup`](https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin/blob/marketplace/skills/mora-paid-setup/SKILL.md)                     | Connect Mora and an ad account, and why tools may be missing      |
| [`paid-performance-overview`](https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin/blob/marketplace/skills/paid-performance-overview/SKILL.md) | How the ads did, per channel and per currency                     |
| [`ad-account-check`](https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin/blob/marketplace/skills/ad-account-check/SKILL.md)                   | What to fix first, and which ads are tired                        |
| [`daily-check`](https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin/blob/marketplace/skills/daily-check/SKILL.md)                             | A morning check of every connected ad account                     |
| [`budget-pacing`](https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin/blob/marketplace/skills/budget-pacing/SKILL.md)                         | Whether spend is on track this month                              |
| [`what-changed`](https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin/blob/marketplace/skills/what-changed/SKILL.md)                           | Who changed a budget or switched something on or off, and when    |
| [`wasted-search-spend`](https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin/blob/marketplace/skills/wasted-search-spend/SKILL.md)             | Google search terms that spent money without a conversion         |
| [`tracking-check`](https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin/blob/marketplace/skills/tracking-check/SKILL.md)                       | Whether the Meta Pixel, Google tag and LinkedIn Insight Tag count |
| [`client-portfolio`](https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin/blob/marketplace/skills/client-portfolio/SKILL.md)                   | Which clients' ad accounts need attention                         |

### `open-ad-audit`

| Skill                                                                                                    | What it does                                                                                    |
| -------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| [`ad-audit`](https://github.com/Mora-AI-Content-Studio/open-ad-audit/blob/main/skills/ad-audit/SKILL.md) | Any brand's ads and its competitors', the gaps between them, a ranked fix list and three briefs |

In Claude Code, run it as `/open-ad-audit:ad-audit`, or ask "audit the ads for example.com and its competitors".

## What it costs

All three plugins are free and MIT licensed.

- `open-ad-audit` needs nothing else. It reads public pages and the library pages you save.
- `mora` and `mora-paid-ads` connect to a Mora account. Signing up is free, with no card. Paid Mora plans add
  workspaces and credits for making ads; see [pricing](https://www.mora-marketer.com/pricing). Connecting an AI tool
  uses no credits.

## Updates

This marketplace serves the newest version we have released. Claude Code doesn't update plugins from marketplaces
outside Anthropic's own unless you ask it to: turn on auto-update once (`/plugin` > **Marketplaces** > `mora-ai`), or
run `/plugin marketplace update mora-ai` when you want the latest. Skills installed with `npx skills` update with
`npx skills update`.

If you also installed Mora from Claude's plugin directory, keep one copy: `claude plugin disable mora@<the other
marketplace>`.

## More

- How the Mora connection, sign-in and approvals work: [mora-marketer.com/developers/mcp](https://www.mora-marketer.com/developers/mcp)
- Every tool Mora's connection lists: [tools and data](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin/blob/main/docs/tools-and-data.md)
- Each plugin's README has its changelog. Issues go to each plugin's own repository.
- MIT licensed.
