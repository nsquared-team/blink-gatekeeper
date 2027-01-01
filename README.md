# blink-gatekeeper

A [Claude Code](https://claude.com/claude-code) skill that teaches your AI agent to call remote APIs (Asana and other connected tools) through **[BlinkMetrics Gatekeeper](https://blinkmetrics.com/gatekeeper/)**, a relay that holds the real API credential so the agent only ever handles a scoped, expiring, revocable `blink_gk_` key.

Once installed, plain-language requests just work:

> Get the title and description of https://app.asana.com/1/…/task/1234567890 using gatekeeper credential blink_gk_…

The skill knows the Gatekeeper base URL, how to parse Asana web URLs into API calls, how to use `opt_fields`, and what every Gatekeeper error means. It also follows strict handling rules for the key (only ever sent to the Gatekeeper endpoint, never echoed or logged).

If a key is set to ask for your approval, Claude shows you the approval link, waits for you, then carries on. It never approves a key itself.

## Install

Into one project (recommended):

```bash
mkdir -p .claude/skills/blink-gatekeeper
curl -fsSL -o .claude/skills/blink-gatekeeper/SKILL.md \
  https://raw.githubusercontent.com/nsquared-team/blink-gatekeeper/main/SKILL.md
```

Or clone it:

```bash
git clone --depth 1 https://github.com/nsquared-team/blink-gatekeeper .claude/skills/blink-gatekeeper
```

For every project on your machine, install to `~/.claude/skills/blink-gatekeeper/` instead.

Claude Code discovers the skill automatically (as `/blink-gatekeeper`) and invokes it whenever a request mentions a Gatekeeper key or calling an API through BlinkMetrics Gatekeeper.

## Getting a Gatekeeper key

Keys are created in [BlinkMetrics](https://app.blinkmetrics.io) on a connection's Gatekeeper tab. The full walkthrough (creating keys, read-only rules, approvals, expiration, the Activity feed, and revocation) is in the guide:

**https://blinkmetrics.com/guides/gatekeeper/**

## License

MIT (see [LICENSE](LICENSE)).
