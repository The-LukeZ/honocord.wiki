# Registering Commands

## Quick Registration (Recommended)

```ts
// register.ts
import { registerCommands } from "honocord";
import * as handlers from "./handlers";

await registerCommands(
  process.env.DISCORD_TOKEN!,
  process.env.DISCORD_APPLICATION_ID!,
  Object.values(handlers)
);
```

Run:

```bash
tsx --env-file=.env register.ts
```

Only registers `SlashCommandHandler` and `ContextCommandHandler`.

## Automation Examples

> [!WARNING]
> It is not recommended to auto-register the commands in development as you can run into ratelimits real quick.

### GitHub Actions

Have a `register` script which runs your `register.ts` file

```yaml
- name: Register commands
  env:
    DISCORD_TOKEN: ${{ secrets.DISCORD_TOKEN }}
    DISCORD_APPLICATION_ID: ${{ secrets.DISCORD_APPLICATION_ID }}
  run: npm run register
```

## Best Practices

- Guild commands for dev → instant feedback
- Global commands for prod
- Always register before deploy
- Add error handling:

```ts
try {
  await registerCommands(...);
  console.log("✅ Registered");
} catch (e) {
  console.error("❌ Failed:", e);
  process.exit(1);
}
```

## Limits

- 100 global commands per app
- 100 guild commands per guild
- Name: 1-32 chars
- Description: 1-100 chars
- 25 options per command

> [!TIP]
> Use subcommands and subcommand groups to not hit the limit.

## Common Issues

- "Application not found" → Wrong `DISCORD_APPLICATION_ID`
- "Invalid token" → Regenerate `DISCORD_TOKEN`
- Global commands not showing → Hit `CTRL + R` / `CMD + R` to refresh Discord (desktop only).
- "Unknown Interaction" → Handler not loaded in bot or the user dismissed an ephemeral response too quick.

---

## Next Steps

- [[Handlers Guide]] - Learn how to handle commands
- [[Quick Start]] - Build your first bot
- [[Environment Variables]] - Configure credentials
