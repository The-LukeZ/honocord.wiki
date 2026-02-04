# Handlers Guide

Handlers are the core of Honocord. Each handler type manages a different kind of Discord interaction.

## Overview

| Handler                 | Interaction Type  | Use Case                |
| ----------------------- | ----------------- | ----------------------- |
| `SlashCommandHandler`   | Slash commands    | `/ping`, `/greet`       |
| `ContextCommandHandler` | Context menu      | Right-click → Apps menu |
| `ComponentHandler`      | Buttons, selects  | Message components      |
| `ModalHandler`          | Modal submissions | Form dialogs            |

> [!IMPORTANT]
> For `ContextCommandHandler` and `ComponentHandler` you **have** to specify all type params - for example:
> - `ContextCommandHandler<MyContext, ContextCommandType.Message>(ContextCommandType.Message)`
> - `ComponentHandler<MyContext, ComponentType.StringSelect>("", ComponentType.StringSelect)`
> 
> Otherwise Typescript doesn't recognize that you provided it in the constructor - if you know how to fix this, please make a PR.

## SlashCommandHandler

Handles slash commands (`/command`) with full autocomplete support.

### Basic Usage

```typescript
import { SlashCommandHandler } from "honocord";

const pingCommand = new SlashCommandHandler()
  .setName("ping")
  .setDescription("Check bot latency")
  .addHandler(async (interaction) => {
    await interaction.reply("🏓 Pong!");
  });
```

### With Autocomplete

```typescript
const searchCommand = new SlashCommandHandler()
  .setName("search")
  .setDescription("Search for items")
  .addStringOption((option) =>
    option
      .setName("query")
      .setDescription("Search query")
      .setAutocomplete(true)
      .setRequired(true)
  )
  .addHandler(async (interaction) => {
    const query = interaction.options.getString("query", true);
    await interaction.reply(`Searching for: ${query}`);
  })
  .addAutocompleteHandler(async (interaction) => {
    const focused = interaction.options.getFocused();

    // Fetch suggestions based on user input
    const choices = [
      { name: "Apple", value: "apple" },
      { name: "Banana", value: "banana" },
      { name: "Cherry", value: "cherry" },
    ].filter((choice) =>
      choice.name.toLowerCase().includes(focused?.value.toLowerCase() || "")
    );

    await interaction.respond(choices);
  });
```

For options, subcommands, see [Discord.js Builders](https://discord.js.org/docs/packages/builders/stable).

---

## ContextCommandHandler

Handles context menu commands (right-click menus in Discord).

### Basic Usage

```typescript
import { ContextCommandHandler, ApplicationCommandType } from "honocord";

const getUserInfo = new ContextCommandHandler<MyContext, ContextCommandType.User>(ContextCommandType.User)
  .setName("Get User Info")
  .addHandler(async (interaction) => {
    const user = interaction.targetUser;
    await interaction.reply(`User: ${user.username}`);
  });

const getMessageInfo = new ContextCommandHandler<MyContext, ContextCommandType.Message>(ContextCommandType.Message)
  .setName("Get User Info")
  .addHandler(async (interaction) => {
    const message = interaction.targetMessage;
    await interaction.reply(`Message ID: ${message.id}`);
  });
```

## ComponentHandler

Handles interactions with message components (buttons, select menus).

### Basic Usage

```typescript
import { ComponentHandler } from "honocord";

const confirmHandler = new ComponentHandler<MyContext, ComponentType.StringSelect>(
  "confirm",
  ComponentType.StringSelect,
).addHandler(async (interaction) => {
  await interaction.update("✅ Confirmed!");
});
```

### With Parsing Custom IDs

```typescript
import { ComponentHandler, parseCustomId } from "honocord";

// Button created with custom id: "delete/message?1234567890"
const deleteHandler = new ComponentHandler("delete").addHandler(
  async (interaction) => {
    const { component, firstParam } = parseCustomId(interaction.custom_id);

    if (component === "message") {
      const messageId = firstParam!;
      // Delete message with ID...
      await interaction.update("Message deleted!");
    }
  }
);
```

For creating components, see [Discord.js Builders](https://discord.js.org/docs/packages/builders/stable).

## ModalHandler

Handles modal (form dialog) submissions.

### Basic Usage

```typescript
import { ModalHandler } from "honocord";

const feedbackHandler = new ModalHandler("feedback").addHandler(
  async (interaction) => {
    const rating = interaction.fields.getString("rating");
    await interaction.reply("Thanks!");
  }
);
```

For creating and showing modals, see [Discord.js Builders](https://discord.js.org/docs/packages/builders/stable/ModalBuilder:Class).

## Loading Handlers

### Individual Loading

```typescript
const bot = new Honocord();
bot.loadHandlers(pingCommand, confirmHandler);
```

### Bulk Loading

```typescript
// handlers/index.ts
export { pingCommand } from "./commands/ping";

// index.ts
import { Honocord } from "honocord";
import * as handlers from "./handlers";

const bot = new Honocord();
bot.loadHandlers(...Object.values(handlers));
// you can also pass as an array:
bot.loadHandlers(Object.values(handlers));
```

### Handler Overwriting

If you load a handler with the same name/prefix, Honocord will warn and overwrite.

## Response Methods

All interaction objects share these methods:

### reply()

Send an initial response:

```typescript
await interaction.reply("Hello!");
// With options or ephemeral: see Discord.js docs
```

### deferReply()

Defer response for long operations:

```typescript
await interaction.deferReply();
// Edit with editReply()
```

### update()

Update the message (for components):

```typescript
await interaction.update("Updated!");
```

### editReply()

Edit a previous reply:

```typescript
await interaction.editReply("Complete!");
```

### deleteReply()

Delete a reply:

```typescript
await interaction.deleteReply();
```

Refer to the [Discord.js Guide](https://discordjs.guide/legacy/slash-commands/response-methods) for more details on these methods.

The only part where Honocord differs is that all methods have a second parameter
to foce the response to be ephemeral so you don't have to pass it in the options object every time:

```typescript
await interaction.reply("Secret message", true); // Ephemeral
```

---

## Best Practices

1. **Keep handlers focused** - One handler, one responsibility
2. **Use ephemeral responses** - Set the second param in the response methods `true` to reduce clutter and protect privacy
3. **Defer long operations** - Use `deferReply()` if processing takes > 2 seconds
4. **Organize by feature** - Group related handlers together - use custom id parsing for components

## Next Steps

- [[Environment Variables]] - Configuration
- [Examples](https://github.com/The-LukeZ/honocord-examples) - Full working implementations
