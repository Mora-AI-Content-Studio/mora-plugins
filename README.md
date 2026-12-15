# Mora AI plugins for Claude

One place to install every Claude plugin Mora AI publishes. Each plugin lives in its own repository; this one only
lists them, so you add one marketplace and install whichever you need.

| Plugin | What it does | Needs |
| --- | --- | --- |
| [`mora`](https://github.com/Mora-AI-Content-Studio/mora-claude-plugin) | Your Mora brand, the ad library, your posts and your Meta, Google and LinkedIn results in Claude. Drafts ads and posts, and schedules Instagram and LinkedIn posts you approve in Mora | A Mora account (the free plan works), with your social profiles and ad accounts connected in Mora |
| [`mora-paid-ads`](https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin) | Only the paid reports: how your Meta, Google and LinkedIn ads did against the period before, per channel and per currency. Every tool reads | A Mora account with an ad account connected |
| [`open-ad-audit`](https://github.com/Mora-AI-Content-Studio/open-ad-audit) | A free audit of any brand's ads from the Meta Ad Library: what has run longest, the gaps against competitors, a ranked fix list and three briefs | Nothing: no account, no API key |

`mora` already includes everything `mora-paid-ads` reads, so install one or the other, not both: each signs in to Mora
separately. Running posts and paid ads? Install `mora`.

## Install

In Claude Code, add the marketplace once:

```
/plugin marketplace add Mora-AI-Content-Studio/mora-plugins
```

Then install the plugins you want, one line each (`mora` or `mora-paid-ads`, not both):

```
/plugin install mora@mora-ai
/plugin install mora-paid-ads@mora-ai
/plugin install open-ad-audit@mora-ai
```

From a terminal, use `claude plugin marketplace add` and `claude plugin install` with the same arguments.

In the Claude app (web or Desktop): **Customize** > **Plugins** > **Add** > **Add marketplace**, paste
`Mora-AI-Content-Studio/mora-plugins`, then add the plugins you want from the list. They work in Cowork and Claude Code.

## What it costs

All three plugins are free and MIT licensed.

- `open-ad-audit` needs nothing else. It reads public pages and the library pages you save.
- `mora-paid-ads` and `mora` connect to a Mora account. Signing up is free, with no card. `mora-paid-ads` also needs a
  Meta, Google or LinkedIn ad account connected in Mora. Paid Mora plans add workspaces and credits for making ads;
  see [pricing](https://www.mora-marketer.com/pricing). Connecting Claude uses no credits.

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
