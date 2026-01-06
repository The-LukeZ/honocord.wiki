Understanding Honocord's architecture and philosophy will help you build better Discord bots.

## Core Philosophy

Honocord is built on three key principles:

### 1. **Handler-Based Architecture**

Instead of monolithic command files, Honocord uses handlers which don't need to return a response.

### 2. **Web-First Design**

Discord interactions are HTTP webhooks at their core. Honocord embraces this by:

- Building on **Hono**, a fast web framework
- Supporting any deployment platform that can run JavaScript
- Leveraging edge computing for global low-latency responses

### 3. **Zero Opinions on Infrastructure**

Honocord doesn't force you into a specific deployment model:

- Run on Cloudflare Workers, Node.js or Bun (idk if other edge platforms can as well, open an issue if there are issues please)
- Integrate with existing Hono applications
- Choose your own database, caching, and storage solutions

## Architecture Overview

```
Discord → HTTP POST → Your Server → Honocord Router → Handler → Response
```

### Request Flow

1. **Discord sends an interaction** to your configured endpoint
2. **Signature verification** ensures the request is from Discord
3. **Honocord routes** the interaction to the appropriate handler and responds prematurely to the request (because you are expected to respond to the interaction yourself)
4. **Handler executes** your business logic
5. **Interaction Response** back to Discord (or deferred for async processing)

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
app.post("/interactions", bot.handle);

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
- [[API Reference]] - Complete method documentation
- [[Examples]] - See full implementations