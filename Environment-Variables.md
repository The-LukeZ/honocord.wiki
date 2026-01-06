# Honocord Environment Variables

## Required (from [Discord Developer Portal](https://discord.com/developers/applications))

```env
DISCORD_TOKEN=your.bot.token.here          # Bot tab → Copy/Reset Token
DISCORD_PUBLIC_KEY=abcdef1234567890...     # General Information → Public Key
DISCORD_APPLICATION_ID=1234567890123456789 # General Information → Application ID
```

`DISCORD_APPLICATION_ID` is only needed for command registration.

> [!WARNING]
> Never commit or share `DISCORD_TOKEN`. Regenerate if exposed.

## Optional

```env
IS_CF_WORKER=true  # Only for Cloudflare Workers deployment
```

## Platform Setup Examples

### Local (.env)

```env
DISCORD_TOKEN=...
DISCORD_PUBLIC_KEY=...
DISCORD_APPLICATION_ID=...
```

Load with:
```bash
node --env-file=.env src/index.js   # or bun --env-file=.env
# or import "dotenv/config";
```

### Cloudflare Workers

Local → `.dev.vars` (add to `.gitignore`):

```env
DISCORD_TOKEN=...
DISCORD_PUBLIC_KEY=...
DISCORD_APPLICATION_ID=...
IS_CF_WORKER=true
```

Production → secrets:

```bash
wrangler secret put DISCORD_TOKEN
wrangler secret put DISCORD_PUBLIC_KEY
wrangler secret put DISCORD_APPLICATION_ID
```

`wrangler.jsonc`:

```jsonc
{
  "vars": {
    "IS_CF_WORKER": "true"
  }
}
```

## Common Errors

- "Bad request signature" → Wrong `DISCORD_PUBLIC_KEY`
- "Unauthorized" → Invalid `DISCORD_TOKEN`
- "Application not found" → Wrong `DISCORD_APPLICATION_ID`

## Security Tips

- `.gitignore`: `.env`, `.dev.vars`
- Separate apps/tokens for dev/prod
- Use platform secrets in production
- Enable only needed bot intents

---

## Next Steps

- [[Registering Commands]] - Deploy your commands to Discord
- [[Quick Start]] - Build your first bot
- [[Cloudflare Workers Guide]] - Deploy the bot to Cloudflare Workers