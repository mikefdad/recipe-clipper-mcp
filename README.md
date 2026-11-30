# Recipe-Clipper MCP server (remote)

The official MCP server for [Recipe-Clipper](https://www.recipe-clipper.com): your own recipe collection inside your assistant. Save a recipe from any link or from pasted text, search what you have saved, sort recipes into folders, keep a shopping list and share a recipe, from Claude, ChatGPT, Cline or any MCP client.

This repository holds the connection instructions only. The server is hosted; there is nothing to install or build.

- Endpoint: `https://www.recipe-clipper.com/api/mcp`
- Transport: Streamable HTTP
- Auth: OAuth. Your client opens a Recipe-Clipper sign-in page the first time; no API key, and no password is given to the AI.
- Official MCP Registry name: `com.recipe-clipper/recipe-clipper`

## Connect

Cline, or any client that takes a JSON config:

    {
      "mcpServers": {
        "recipe-clipper": {
          "type": "streamableHttp",
          "url": "https://www.recipe-clipper.com/api/mcp"
        }
      }
    }

Claude (web or desktop): Settings > Connectors > Add custom connector > paste the endpoint URL.
Step by step for each app: https://www.recipe-clipper.com/ai-connector

## Tools (16)

Read: search_recipes, get_recipe, list_folders, get_shopping_list
Change: save_recipe_from_url, save_recipe_from_text, edit_recipe, delete_recipe, create_folder, add_recipe_to_folder, remove_recipe_from_folder, add_to_shopping_list, remove_from_shopping_list, clear_shopping_list, share_recipe, stop_sharing

## Also on iPhone

Recipe-Clipper is a free iPhone app in the App Store: https://apps.apple.com/app/id6832420080

## Pricing

New accounts get every feature free for 48 hours. After that, Recipe-Clipper Premium is US$6.99 a month or US$49.99 a year, cancel anytime; your saved recipes stay readable either way. The shopping list and share links are Premium. Details: https://www.recipe-clipper.com/pricing

## Support

support@recipe-clipper.com · Privacy: https://www.recipe-clipper.com/privacy · Terms: https://www.recipe-clipper.com/terms
