This page gets Ticket-Bot running with the fewest steps. Use [Installation](Installation) when you need more detail.

## 1. Requirements

Install:

- Git
- Bun 1.0 or newer

Ticket-Bot can also run built output with Node.js 20 or newer, but the documented setup path uses Bun.
For Node.js and npm commands, see [Installation](Installation#run-with-nodejs-and-npm).

If Bun is not installed yet, run the command for your operating system.

Windows PowerShell:

```powershell
powershell -c "irm bun.sh/install.ps1 | iex"
```

macOS or Linux:

```bash
curl -fsSL https://bun.com/install | bash
```

Close and reopen your terminal, then check the installation:

```bash
bun --version
```

If `bun` is not recognized, see the [official Bun installation guide](https://bun.com/docs/installation). Linux users also need the `unzip` package installed.

## 2. Clone and Install

```bash
git clone https://github.com/Sayrix/Ticket-Bot.git
cd Ticket-Bot
bun install
```

## 3. Create the Environment File

Create `config/.env`:

```env
DISCORD_TOKEN=your_bot_token_here
DB_FILE_NAME=file:.data/ticket-bot.db
TICKETPM_PASSKEY=
```

`TICKETPM_PASSKEY` is optional unless you want authenticated ticket.pm transcript uploads.

## 4. Create the Config File

Copy the example config:

```bash
cp config/config.example.ts config/config.ts
```

On Windows PowerShell:

```powershell
Copy-Item config/config.example.ts config/config.ts
```

Edit `config/config.ts` and replace every placeholder ID with real Discord IDs:

- `clientId`: your Discord application ID.
- `guildId`: your server ID.
- `logs.channelId`: the channel for ticket audit logs.
- `tickets.staffRoleIds`: roles that should manage tickets.
- `ticketTypes.*.categoryId`: categories where ticket channels should be created.
- `panels.*.channelId`: channels where the bot should post ticket panels.

## 5. Invite the Bot

In the Discord Developer Portal, create an invite URL with:

- Scope: `bot`
- Scope: `applications.commands`
- Permission: `Administrator` for the simplest setup

The current v4 bot only requests the `Guilds` gateway intent in code for core operations. However, the **Message Content** intent is required in the Discord Developer Portal if you want to use the transcript features. Without it, transcripts will be empty.

## 6. Push the Database Schema

```bash
bun run drizzle:push
```

This creates or updates the SQLite/libSQL tables used for tickets and panel tracking.

## 7. Start the Bot

```bash
bun run start
```

On startup, the bot:

- Connects to Discord.
- Deploys slash commands to the configured guild.
- Validates the guild and panel channels.
- Syncs ticket panel messages.
- Applies the configured bot presence.

When the bot is ready, open the configured panel channel and test creating a ticket.
