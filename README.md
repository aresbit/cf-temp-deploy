# cf-temp-deploy

Deploy a Cloudflare Worker to the public internet with **zero signup, zero login** using
`wrangler deploy --temporary`. The account self-destructs after 60 minutes unless you claim it.

Built and verified against [Cloudflare's Temporary Accounts announcement](https://blog.cloudflare.com/temporary-accounts/).

## Quick start

```bash
cd temp-acct-demo
bunx wrangler deploy --temporary   # or: npx wrangler deploy --temporary
```

Output gives you a live `*.workers.dev` URL and a **Claim URL** (60-min window to make it permanent).

```bash
curl https://temp-acct-demo.<account-slug>.workers.dev
# -> Hello from a Cloudflare temporary account!
```

## What's here

| Path | What |
|------|------|
| `temp-acct-demo/` | Minimal Worker (`worker.js` + `wrangler.toml`) you can deploy as-is |
| `cloudflare-temporary-accounts-guide.md` | Hands-on guide with real output + gotchas (中文) |
| `skills/cf-temp-deploy/SKILL.md` | Claude Code skill that automates the deploy flow |

## Gotchas (tested)

- `--temporary` works in wrangler `4.103.0` even though `wrangler deploy --help` doesn't list it yet.
- `compatibility_date` **cannot be in the future** → `code 10021`. Use today or earlier.
- Re-deploying in the same dir within 60 min reuses the account (`reused`), it won't re-create.

## Notes

- Temporary account = temporary data. Everything (Worker + bound resources like D1) is wiped at 60 min unless claimed.
- The Claim URL is account-control credential — don't leak it.
- For long-lived projects use normal `wrangler login`.

## License

MIT
