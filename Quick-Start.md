This guide will help you create your first Discord bot with Honocord in a few minutes.

## Step 1: Create Your Bot File

Create `src/index.ts`:

```typescript
import { Honocord, SlashCommandHandler } from "honocord";

// Initialize Honocord
const bot = new Honocord();

// Create a simple command
const pingCommand = new SlashCommandHandler()
  .setName("ping")
  .setDescription("Replies with Pong!")
  .addHandler(async (interaction) => {
    await interaction.reply("🏓 Pong!");
  });

// Load the command
bot.loadHandlers(pingCommand);

// Export the app
export default bot.getApp();
```

## Step 2: Register Commands with Discord

Create `src/register.ts`:

```typescript
import { registerCommands } from "honocord";
import { pingCommand } from "./index";

await registerCommands(
  process.env.DISCORD_TOKEN!,
  process.env.DISCORD_APPLICATION_ID!,
  pingCommand
);
```

Run the registration script:

```bash
# Node.js
node --env-file=.env src/register.ts

# Bun
bun --env-file=.env src/register.ts
```

## Step 3: Run Your Bot Locally

For local development with Bun:

```bash
bun --hot src/index.ts
```

For Node.js:

```bash
npx tsx watch src/index.ts
```

## Step 4: Configure Discord Interactions Endpoint

1. Use a tunneling service like [ngrok](https://ngrok.com/):

   ```bash
   ngrok http 3000
   ```

2. Copy the HTTPS URL (e.g., `https://abc123.ngrok.io`)

3. Go to your [[Discord Application](https://discord.com/developers/applications)](https://discord.com/developers/applications)

4. Navigate to "General Information"

5. Set "Interactions Endpoint URL" to: `https://abc123.ngrok.io/`

6. Discord will verify the endpoint - it should show a green checkmark

## Step 5: Test Your Bot

1. Invite your bot to a server using this URL format:
   ```
   https://discord.com/api/oauth2/authorize?client_id=YOUR_APP_ID&scope=applications.commands
   ```

2. In Discord, type `/ping`

3. Your bot should respond with "🏓 Pong!"

## Adding More Features

### Add Command Options

```typescript
const greetCommand = new SlashCommandHandler()
  .setName("greet")
  .setDescription("Greet someone")
  .addStringOption((option) =>
    option
      .setName("name")
      .setDescription("Person to greet")
      .setRequired(true)
  )
  .addHandler(async (interaction) => {
    const name = interaction.options.getString("name", true);
    await interaction.reply(`Hello, ${name}! 👋`);
  });

bot.loadHandlers(greetCommand);
```

### Add Interactive Components

```typescript
import { ActionRowBuilder, ButtonBuilder } from "honocord";

const buttonCommand = new SlashCommandHandler()
  .setName("button")
  .setDescription("Shows a button")
  .addHandler(async (interaction) => {
    await interaction.reply(
      {
        content: "Click the button!",
        components: [
          new ActionRowBuilder<ButtonBuilder>()
            .addComponents(
              new ButtonBuilder()
               .setCustomId("mybutton")
               .setLabel("Click Me!")
               .setStyle(1) // Primary
          )
        ],
      },
      true // If you don't want to manually pass the ephemeral flag every time, just use the second argument!
    );
  });

bot.loadHandlers(buttonCommand);
```

## Next Steps

- [[Handlers Guide]] - Learn about different handler types
- [[Cloudflare Workers Guide]] - Deploy to production
- [[How It Works]] - Understand the architecture