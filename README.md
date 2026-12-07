# PlantaeLight MCP connector

[![mcptry](https://mcptry.com/badge/com.plantaelight/lights)](https://mcptry.com/servers/com.plantaelight/lights)

Remote [MCP](https://modelcontextprotocol.io) server for [PlantaeLight](https://plantaelight.com) grow lights. Connect Claude, ChatGPT, Gemini, Cursor, VS Code or any other MCP client to your lights.

| | |
|---|---|
| **Server URL** | `https://mcp.plantaelight.com` |
| **Transport** | Streamable HTTP |
| **Auth** | OAuth 2.1 (PKCE, Dynamic Client Registration), sign in with your PlantaeLight account |
| **MCP Registry name** | `com.plantaelight/lights` ([server.json](./server.json)) |
| **Requires** | PlantaeLight Pro, or a Business workspace where you're Admin or Operator |
| **Manual** | [manual.plantaelight.com/#ai-assistants](https://manual.plantaelight.com/#ai-assistants) |

This repository documents the hosted server; the server itself is operated by PlantaeLight and is not self-hostable.

## Tools

| Tool | Type | What it does |
|---|---|---|
| `list_devices` | read | Your lights and groups: name, online, power, brightness, running recipe |
| `get_device_status` | read | Power, brightness, colour channel levels, grow day, stage, next stage, light hours today |
| `set_power` | write | Switch a light or group on or off |
| `set_brightness` | write | Set brightness 0–100 % |
| `set_color_channels` | write | Set colour channels (Hyper Red, Deep Blue, …) 0–100 % in one command |
| `list_recipes` | read | PlantaeLight and your own grow recipes with stages |
| `start_recipe` | write, destructive | Start a recipe (replaces the running one) |
| `pause_recipe` / `resume_recipe` | write | Pause or resume a running recipe |

Every write tool accepts a single light or a group/room. There are no account, billing, sharing or delete tools.

## Setup

With PlantaeLight Pro you can connect your lights to an AI assistant. Then you can simply ask:

- "Which of my lights are on?"
- "Dim the basil shelf to 40 %."
- "Switch everything off for the night."
- "What day of the recipe is the tomato tent on, and when does the next stage start?"
- "Start the Basil recipe on the kitchen light, lights on at 6:00."
- "Pause the recipe on the balcony light."

**You need:** PlantaeLight Pro (or a Business workspace where you're Admin or Operator) and an AI app that supports MCP connectors.

**The address to add:** `https://mcp.plantaelight.com`

## Claude (claude.ai, desktop and mobile app)

1. Open **Customize → Connectors** (claude.ai/customize/connectors), choose **+ Add** and then **Add custom connector**.
2. URL: `https://mcp.plantaelight.com`, choose **Continue**. Name: `PlantaeLight`. Sign-in method: **OAuth** (if asked: **Automatic registration (DCR)**). Choose **Add**.
3. Choose **Connect**. A PlantaeLight page opens and shows what Claude will be able to do. Choose **Continue with Apple**, **Continue with Google** or **Continue with email** and sign in with the PlantaeLight account that owns your lights.
4. Back in Claude, turn on the PlantaeLight connector in a chat (**+** below the message box → **Connectors**) and ask away.

Claude Code: run `claude mcp add --transport http plantaelight https://mcp.plantaelight.com`, then `/mcp` to sign in.

## ChatGPT

1. On chatgpt.com, open **Plugins**, choose **+** and then **Add custom MCP server**.
2. Name `PlantaeLight`, URL `https://mcp.plantaelight.com`, authentication **OAuth**. Confirm the notice and choose **Create as a plugin**.
3. Sign in with your PlantaeLight account, then pick PlantaeLight in a chat by typing **@**.

ChatGPT only lets custom servers switch or dim lights on Business, Enterprise and Edu plans. On other plans it can read your lights' status but not change it.

## Gemini CLI

Install the extension (this repository):

```bash
gemini extensions install https://github.com/plantaelight/mcp-connector
```

Then start Gemini CLI and run `/mcp auth plantaelight` to sign in. Without the extension: `gemini mcp add --transport http plantaelight https://mcp.plantaelight.com`.

## Cursor and VS Code

- **Cursor:** Settings → MCP → **Add new MCP server**, or put this in `~/.cursor/mcp.json`:
  `{"mcpServers": {"plantaelight": {"url": "https://mcp.plantaelight.com"}}}`
- **VS Code:** Command palette → **MCP: Add Server** → HTTP → `https://mcp.plantaelight.com`.

Both open the PlantaeLight sign-in in your browser the first time.

## What the assistant can and can't do

It **can** see your lights and their status, switch them on and off, change the brightness, set the colour channels one by one (Hyper Red, Deep Blue …), list recipes, and start, pause or resume a recipe. It works on single lights and on whole groups: your groups from the app and, in a Business workspace, rooms ("Switch off the kitchen group").

It **can't** see or change your account, subscription, payments, sharing or anything else, and it can't delete anything.

Your AI app asks you before it changes something on a light (you can choose to allow some actions without asking in the app's settings). Starting a recipe replaces the recipe that is running on that light, so the assistant tells you first. Changes made through an assistant show up in the light's history like changes from the app.

A light that is offline can't be switched or dimmed; recipe changes reach it when it's back online.

## Disconnect

- In the PlantaeLight app: **Settings → Integrations → AI assistants → Disconnect**. This disconnects every AI app at once.
- Or remove the connector in your AI app.

To connect again later, just add it again and sign in.

## Troubleshooting

- **"Not available yet" after sign-in:** AI assistants need PlantaeLight Pro (or a Business workspace where you're Admin or Operator).
- **"Invalid client" or the connection stopped working:** remove the connector in your AI app and add it again.
- **The assistant needs your time zone** to start, pause or resume a recipe. Just tell it, for example "I'm in Berlin".

Questions? support@plantaelight.com

## Privacy

The connector only reads and controls your lights and recipes. What your AI app does with the answers is covered by that app's privacy policy. See the [PlantaeLight privacy policy](https://plantaelight.com/privacy).

## Support

support@plantaelight.com · Issues in this repository are welcome too.

© PlantaeLight LLC
