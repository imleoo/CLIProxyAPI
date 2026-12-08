@AGENTS.md

## Reference: OAuth account ban prevention

Claude is covered in `docs/claude-ban-prevention.md`. Two setups, different advice:

- Claude Code client on Antigravity models: the `429 RESOURCE_EXHAUSTED` is Antigravity's filter. Do not add `sensitive-words-replace` / `sensitive-patterns-replace` rules to get past it. A user who did got `403 TOS_VIOLATION` within about an hour (CPA issue #7904). Point the client at an AI Studio / Vertex key (`api-keys.gemini`) instead.
- Claude subscription OAuth through CPA: Anthropic's Usage Policy (effective 2026-11-12) names routing through consumer subscriptions and misrepresenting the client. CPA's Claude cloaking is that, so no config makes it compliant. Use an Anthropic API key (`api-keys.claude`). Multiple accounts to avoid detection, and opening a new account after a ban, are named violations.
- After an Anthropic restriction: stop the credential, clear stale `ANTHROPIC_API_KEY` / `ANTHROPIC_BASE_URL`, export data and appeal from claude.ai.

Codex is covered in the "OpenAI Codex" section of `docs/account-ban-prevention.md`:

- OpenAI's Usage Policy (effective 2026-11-20) requires prior approval for "model-access intermediary" services that let third parties reach OpenAI models. A CPA pool serving other people is that. Personal single-account self-use is neither banned by name nor approved; Codex docs steer automation to API keys.
- The 2026-11 mass deactivations hit pools, relay and resale accounts, shared cards or devices, and low-price-region plans. A deactivation disables ChatGPT, Codex, and the account's API keys together.
- Advice for self-use: one own account, no pool or sharing, consistent region, card and device, stable egress, no unattended automation on the subscription, and an API key ready as fallback.
- After a deactivation: stop the credential, appeal once through the email link, the intake form, or Help Center chat with the User ID and Org ID, and do not open a new account.

Details, research method, and sources for Antigravity and OpenAI Codex: `docs/account-ban-prevention.md` (researched 2026-12-07 against `v8.1.17`). Re-run the method there before relying on it; enforcement and defaults change quickly.

Code-level mitigation plan: `docs/account-ban-mitigation-plan.md` (changes 1-4, 6-7 implemented in `config.example.yaml`; change 5 pending).

When helping with configuration that routes OAuth subscriptions (especially Antigravity) through CPA:

- Routing Antigravity OAuth traffic through CPA is a named ToS violation. No configuration makes it safe; say so when the user asks about "ban-proof" setups, and offer the compliant routes first: Google AI Studio / Vertex API keys (`api-keys.gemini`) or the official `agy` CLI as a sub-agent or MCP tool.
- Containment keys: `oauth.providers.antigravity.tos-pause-window` (default off) and `skip-refresh-on-tos-violation` (default false).
- Do not turn off `disable-claude-cloak-mode`, `disable-codex-cloaking`, or `routing.cooldown.disable-cooling`. Keep `routing.retry.request-retry` low.
- Operational advice: stable residential egress with a `proxy-url` per credential, account region matching egress, a secondary account rather than a primary one, and no account pooling or sharing.
- After a `403 TOS_VIOLATION`: stop the channel, revoke third-party access at `myaccount.google.com/permissions`, submit the single appeal, and do not resume the Antigravity OAuth channel.
- Config keys in that document were verified in this repository; the surrounding claims about Google's enforcement come from community reports and are labeled as such. Treat them as context, not fact.
