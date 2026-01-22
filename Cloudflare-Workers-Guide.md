Hono is designed (primarily) for Cloudflare Workers, while Honocord works well with handling async interactions automatically to fit within Workers' limits.

## Why Cloudflare Workers?

- Global edge deployment with low latency
- Generous free tier (100k requests/day)
- No cold starts, instant scaling
- Honocord auto-manages async via `waitUntil`

[**See a full example here**](https://github.com/The-LukeZ/honocord-examples/tree/main/examples/cloudflare-workers)

## Project Setup

### 1. Initialize

```bash
pnpm create cloudflare@latest my-discord-bot
cd my-discord-bot
pnpm add honocord
```

### 2. wrangler.jsonc

```jsonc
{
  "name": "my-discord-bot",
  "main": "src/index.ts",
  "compatibility_date": "2024-01-01",
  "vars": {
    "IS_CF_WORKER": "true"
  }
}
```

### 3. Bot Entry Point

```typescript
// src/index.ts
import { Honocord } from "honocord";
import * as handlers from "./handlers";

const bot = new Honocord({ isCFWorker: true }); // Auto-detected via IS_CF_WORKER
bot.loadHandlers(...Object.values(handlers));

export default bot.getApp(); // Export as Worker fetch handler
```

### 4. Example Handler

```typescript
// src/handlers.ts
import { SlashCommandHandler } from "honocord";

export const pingCommand = new SlashCommandHandler()
  .setName("ping")
  .setDescription("Check bot latency")
  .addHandler(async (interaction) => {
    await interaction.reply("🏓 Pong!");
  });
```

## Secrets (never use plain env vars)

```bash
npx wrangler secret put DISCORD_TOKEN
npx wrangler secret put DISCORD_PUBLIC_KEY
npx wrangler secret put DISCORD_APPLICATION_ID
```

Or have an `.env` file and bulk upload your secret with
```bash
npx wrangler secret bulk .env
```

## Local Development

```bash
wrangler dev  # Runs at http://localhost:8787
# Expose publicly for Discord testing:
cloudflared tunnel --url http://localhost:8787  # Recommended
# or
ngrok http 8787
```

## Production Deployment

### 1. Deploy

```bash
pnpm run deploy  # Outputs your Worker URL, e.g., https://my-discord-bot.username.workers.dev/
```

### 2. Register Commands (run locally, not on Worker)

```typescript
// src/register.ts
import { registerCommands } from "honocord";
import * as handlers from "./handlers/index"; // Assuming you have a src/handlers/index.ts file

await registerCommands(
  process.env.DISCORD_TOKEN!,
  process.env.DISCORD_APPLICATION_ID!,
  Object.values(handlers)
);
```

```json
// package.json
{
  "scripts": {
    "register": "tsx --env-file=.env src/register.ts"
  },
  "devDependencies": {
    "tsx": "latest"
  }
}
```

And then run with `pnpm register`.

### 3. Discord Setup

- In Discord Developer Portal → Your App → General Information
- Set Interactions Endpoint URL to your Worker URL
- Save → Discord verifies automatically

## Type Safety (optional but recommended)

When you deploy on Workers, you should use the wrangler script `cf-typegen` automatically provided upon project creation.

This creates a `worker-configuration.d.ts` file which exports a type `Env` which you can use in your project (automatically usable, no import needed).

```typescript
// src/types.ts
import type { BaseHonocordEnv, BaseInteractionContext } from "honocord";

// `Env` is from the generates types by wrangler
type WorkerEnv = Env;

export type MyEnv = BaseHonocordEnv<WorkerEnv>;
export type Context = BaseInteractionContext<WorkerEnv>;
```

Usage in handler:

```typescript
import type { Context } from "./types";

await interaction.context.env.MY_KV.get("key");
// Don't confuse .context with .contexts ...
```

[**See a full example here**](https://github.com/The-LukeZ/honocord-examples/tree/main/examples/cloudflare-workers)

## Best Practices

- Use secrets only
- Keep handlers lightweight (≤50ms CPU)
- Store data in KV, D1, or Durable Objects
- Monitor with `wrangler tail`
- Update `compatibility_date` un a regular basis

## Common Issues

- **CPU limit exceeded**: Split work or use Durable Objects - ultimately you can also purchase the **Workers Paid** plan for 5$/Mon
- **Verification fails**: Double-check public key, URL (with `/`), and deployment
- **Module not found**: Use correct paths/extensions

## Next Steps

- [[Handlers Guide]]
- [[Environment Variables]]
- [[How It Works]]
