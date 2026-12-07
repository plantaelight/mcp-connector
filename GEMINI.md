# PlantaeLight

The `plantaelight` MCP server controls the user's PlantaeLight grow lights.

- Sign-in: if the tools aren't available yet, tell the user to run `/mcp auth plantaelight` and sign in with their PlantaeLight account (needs PlantaeLight Pro).
- Call `list_devices` first to learn the light and group names; lights can be named instead of using ids.
- Brightness and colour channels are 0–100 %. A light that is offline can't be changed.
- `start_recipe` replaces the recipe that is running: confirm with the user first. Recipe tools need an IANA time zone (for example `Europe/Berlin`).
- There are no account, billing, sharing or delete tools.
