# Installation

This page explains the non-Docker installation path. For containers, see [Docker Setup](Docker-Setup).

## Requirements

Ticket-Bot v4 expects:

- Bun 1.0 or newer OR Node.js 20 or newer
- Git
- A Discord bot token
- A Discord server where you can invite the bot

The project uses TypeScript, `@discordjs/core`, Drizzle, and a SQLite/libSQL database URL.

## Install Dependencies

```bash
git clone https://github.com/Sayrix/Ticket-Bot.git
cd Ticket-Bot
bun install
```

## Environment Variables

Ticket-Bot reads environment variables from `config/.env`.

Create `config/.env`:

```env
DISCORD_TOKEN=your_bot_token_here
DB_FILE_NAME=file:.data/ticket-bot.db
TICKETPM_PASSKEY=
```

| Variable | Required | Purpose |
| --- | --- | --- |
| `DISCORD_TOKEN` | Yes | Bot token from the Discord Developer Portal. |
| `DB_FILE_NAME` | Yes | SQLite/libSQL database URL used by Drizzle. |
| `TICKETPM_PASSKEY` | No | Passkey used for ticket.pm transcript uploads. |

For local SQLite, use a file URL such as:

```env
DB_FILE_NAME=file:.data/ticket-bot.db
```

Keep `.data/` backed up because it stores ticket records and tracked panel messages.

## Configuration File

Copy the example:

```bash
cp config/config.example.ts config/config.ts
```

PowerShell:

```powershell
Copy-Item config/config.example.ts config/config.ts
```

Then edit `config/config.ts`. At minimum, replace:

- `clientId`
- `guildId`
- `logs.channelId`
- `tickets.staffRoleIds`
- each `ticketTypes.*.categoryId`
- each `panels.*.channelId`

See [Configuration](Configuration) for every option.

## Database Setup

Run:

```bash
bun run drizzle:push
```

This applies the schema from `src/db/schema.ts`. The schema stores:

- Tracked panel messages.
- Application metadata.
- Ticket records, including creator, channel, status, claim, close reason, invited users, and transcript URL.

## Slash Commands

The bot deploys slash commands automatically on startup. You can also deploy them manually:

```bash
bun run deploy:commands
```

Commands are deployed to the configured `guildId`, so they should appear quickly in that server.

## Start the Bot

```bash
bun run start
```

Useful package scripts:

| Command | Purpose |
| --- | --- |
| `bun run start` | Start the bot. |
| `bun run deploy:commands` | Deploy slash commands without keeping the bot online. |
| `bun run drizzle:push` | Apply database schema changes. |
| `bun run typecheck` | Run TypeScript checks. |
| `bun run lint` | Run Biome linting. |
| `bun run format` | Check formatting. |
| `bun run format:fix` | Rewrite formatting. |
| `bun run build` | Build the project. |

## Startup Behavior

When the bot starts, it:

1. Loads `config/.env`.
2. Imports `config/config.ts`.
3. Connects to Discord.
4. Validates that the configured guild is accessible.
5. Warns if the bot does not have Administrator.
6. Validates configured panel channels.
7. Deploys slash commands.
8. Syncs panel messages.
9. Applies configured presence.
10. Starts telemetry according to the config.

