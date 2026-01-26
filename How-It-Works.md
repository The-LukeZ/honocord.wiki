Understanding Honocord's architecture and philosophy will help you build better Discord bots.

## Key Components

### The Honocord Class

The main orchestrator that:

- Manages handler registration
- Routes incoming interactions
- Handles signature verification
- Manages execution context (standard vs. Cloudflare Workers)

```typescript
const bot = new Honocord({
  isCFWorker: true,    // Enable CF Workers mode
  debugRest: false     // Enable REST API debugging
});
```

### Handlers

Four handler types cover all Discord interaction types:

| Handler | Purpose | Example |
|---------|---------|---------|
| `SlashCommandHandler` | Slash commands | `/ping` |
| `ContextCommandHandler` | Context menu commands | Right-click → Apps → Report |
| `ComponentHandler` | Buttons, select menus | Button clicks |
| `ModalHandler` | Form submissions | Modal submits |

### Interaction Objects

When a handler executes, it receives a typed interaction object:

- `ChatInputCommandInteraction` - Slash command with options
- `UserCommandInteraction` - User context menu
- `MessageCommandInteraction` - Message context menu
- `MessageComponentInteraction` - Button/select menu click
- `ModalInteraction` - Modal form submission
- `AutocompleteInteraction` - Autocomplete requests

These objects provide:
- **Typed option resolvers** - Get command options with type safety
- **Response methods** - `reply()`, `deferReply()`, `update()`, etc.
- **Context information** - User, guild, channel, permissions
- **Utility methods** - Check premium status, guild/DM detection

## Custom ID System

Honocord uses a path-based custom ID system for components and modals:

```
prefix/component/path?param1/param2/param3
```

**Example:**

```typescript
// Button with custom ID: "report/user?123456789"
new ButtonBuilder()
  .setCustomId("report/user?123456789")
  .setLabel("Report User");

// Handler matches by prefix
const reportHandler = new ComponentHandler("report")
  .addHandler(async (interaction) => {
    const { component, firstParam } = parseCustomId(interaction.custom_id);
    // component = "user"
    // firstParam = "123456789"
  });
```

This enables:
- **Prefix matching** - One handler for multiple related components
- **Parameter passing** - Pass data through custom IDs
- **Hierarchical organization** - Structure your component logic

## Execution Modes

### Standard Mode

For Node.js, Bun, Deno, and most platforms:

```typescript
// Handles interaction synchronously
await this.createInteraction(c, interaction);
```

### Cloudflare Workers Mode

For edge platforms with execution limits:

```typescript
// Uses waitUntil for async processing
c.executionCtx.waitUntil(
  this.createInteraction(c, interaction)
);
return c.json({}, 202); // Immediate response
```

You can also use the environment variable to set the Mode

## Type Safety

Honocord is fully typed throughout:

```typescript
// Command options are typed
const name = interaction.options.getString("name", true); // string

// Conditional types work
if (interaction.inGuild()) {
  // TypeScript knows guild properties are available
  const guildId = interaction.guildId; // Snowflake
}

// Component types are preserved
const button = new MessageComponentInteraction<ComponentType.Button>(...);
```

## Integration with Existing Apps

Honocord plays nicely with existing Hono applications:

```typescript
const app = new Hono();

// Your existing routes
app.get("/", (c) => c.text("Hello"));
app.get("/api/users", getUsersHandler);

// Add Discord interactions
const bot = new Honocord();
app.post("/interactions", bot.handle); // This only responds to post requests on this route
// you have to mount the honocord app due to type issues and to make it as easy as possible
app.mount("/discord", bot.getApp().fetch);

export default app;
```

Or use the standalone app:

```typescript
const bot = new Honocord();
export default bot.getApp(); // Includes a health check GET route
```

## Security

### Signature Verification

Every request is verified using Ed25519 signatures to verify if a request is coming from Discord.

### Environment Variables

Sensitive data is accessed through environment variables you need to set.  
Never hardcode credentials in your source code.

## Performance Considerations

### Response Times

- **Synchronous replies** - < 3 seconds to respond
- **Deferred or replied interactions** - Up to 15 minutes to edit

### Edge Computing Benefits

When deployed to Cloudflare Workers:

- **Global deployment** - Run across the globe, ensuring low latency
- **Automatic scaling** - Handle traffic spikes effortlessly
- **Zero Cost** - Cloudflare Workers has a generous free tier you can use to deploy your bot!

## Design Patterns

### Separating Handlers

Keep handlers in separate files for organization:

```
src/
|__handlers/
   |__commands/
      |__ping.ts
      |__greet.ts
   |__components/
      |__confirm.ts
      |__cancel.ts
   |__modals/
      |__report.ts
|__index.ts
|__register.ts
```

### Shared Logic

Extract common functionality to go into the direction of functional programming:

```typescript
// utils/permissions.ts
export function requireAdmin(interaction: ChatInputCommandInteraction) {
  if (!hasAdminPermission(interaction)) {
    await interaction.reply("You need admin permissions!", true);
    return false;
  }
  return true;
}
```

```typescript
// handlers/ban.ts
.addHandler(async (interaction) => {
  if (!requireAdmin(interaction)) return;
  // Admin-only logic
});
```

### State Management

Since interactions are stateless HTTP requests, you gotta implement the following ways to handle state:

- **Short-term state** - Use component custom IDs
- **Long-term state** - Use external storage (KV, D1, Durable Objects, databases, Redis, whatever banana you wanna use)

## Next Steps

- [[Handlers Guide]]- Deep dive into each handler type
- [Examples](https://github.com/The-LukeZ/honocord-examples) - See full implementations