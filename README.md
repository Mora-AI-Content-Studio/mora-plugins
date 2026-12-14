# Mora AI plugins for Claude

One place to install every Claude plugin Mora AI publishes. Each plugin lives in its own repository; this one only
lists them, so you add one marketplace and install whichever you need.

| Plugin | What it does | Needs |
| --- | --- | --- |
| [`open-ad-audit`](https://github.com/Mora-AI-Content-Studio/open-ad-audit) | A free audit of any brand's ads from the Meta Ad Library: what has run longest, the gaps against competitors, a ranked fix list and three briefs | Nothing: no account, no API key |
| [`mora-paid-ads`](https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin) | How your Meta, Google and LinkedIn ads did against the period before, per channel and per currency. Every tool reads | A Mora account with an ad account connected |
| [`mora`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin) | Your Mora brand, the ad library and your results in Claude, with drafts you approve in Mora | A Mora account (the free plan works) |

## Install

In Claude Code:

```
/plugin marketplace add Mora-AI-Content-Studio/mora-plugins
/plugin install open-ad-audit@mora-ai
```

Swap `open-ad-audit` for `mora-paid-ads` or `mora`. From a terminal, use `claude plugin marketplace add` and
`claude plugin install` with the same arguments.

In the Claude app (web or Desktop): **Add** > **Add marketplace**, paste `Mora-AI-Content-Studio/mora-plugins`, then
install a plugin from the list. It works in Cowork and Claude Code.

## Updates

This marketplace serves the newest version we have released. Claude Code doesn't update plugins from marketplaces
outside Anthropic's own unless you ask it to. Turn on auto-update once (`/plugin` > **Marketplaces** > `mora-ai`), or
run `/plugin marketplace update mora-ai` when you want the latest.

If you also installed Mora from Claude's plugin directory, keep one copy: `claude plugin disable mora@<the other
marketplace>`.

## More

- How the Mora connection, sign-in and approvals work: https://www.mora-marketer.com/developers/mcp
- Each plugin's README has its tools, skills and changelog.
- MIT licensed. Issues go to each plugin's own repository.
