# Simmer

![Simmer icon: a red pot with steam](assets/icon.png)

Use your private [Simmer](https://simmerchef.app/connect) cookbook from Claude. Find and show recipes you saved, scale them, keep a new recipe from the chat, change a saved one, organize Favorites and collections, or import a recipe from a link.

## Before you start

You need an approved Simmer account. Sign in at [simmerchef.app](https://simmerchef.app) first. New accounts are approved by hand, so there can be a wait, and the tools don't work until then.

## Connect

1. Install the plugin.
2. Connect the `simmer` server when Claude asks. In Claude Code, run `/mcp` and choose it.
3. Sign in to Simmer in your browser and choose what Claude may do.

| Permission | What Claude can do |
|---|---|
| Read-only (selected at first) | Search and show your recipes and collections, and friends' shared recipes |
| Import only | Import recipes from links; it can't read your cookbook |
| Full access | All of the above, plus save and change recipes, and organize Favorites and collections |

You can change this or disconnect at any time in Simmer under **Profile > Connected assistants**. Never paste a password or access token into a chat.

## Things to try

- "Show me the pasta recipes in my Simmer cookbook."
- "Show my lentil soup recipe for 8 people."
- "Write a quick shakshuka recipe and preview it in Simmer." (Full access)
- "Add my lemon cake to a collection called Birthdays." (Full access)

## What's included

- **A connection to Simmer's server** at `https://simmerchef.app/api/mcp`, with sign-in through OAuth.
- **One skill**, `simmer-cookbook`, which tells Claude how to use the Simmer tools.

The plugin has no hooks, scripts or programs, and runs nothing on your computer.

### Tools

| Tool | What it does |
|---|---|
| `search_recipes`, `get_recipe`, `list_collections` | Look up recipes and collections |
| `show_recipes` | Shows recipes or collections as a card |
| `preview_recipe` | Shows a recipe from the chat without adding it to the cookbook |
| `save_preview` | Saves a previewed recipe |
| `update_recipe` | Saves a new version of a recipe; the earlier one stays in its History |
| `set_favorite` | Adds a recipe to Favorites or takes it out |
| `create_collection`, `add_to_collection`, `remove_from_collection` | Organize collections |
| `import_recipe`, `get_import_status` | Import a recipe from a public link and follow its progress |

Simmer can't delete recipes or collections from a chat.

## Your data

- **Sent to Simmer:** the requests Claude makes with these tools, such as search words, recipe text you preview or save, and links you import. Simmer doesn't receive the rest of your chat.
- **Sent to Claude:** what it asks Simmer for, such as the recipes it opens.
- **Other services:** Simmer uses third-party services to read imported links and to host the app, listed in the privacy policy.
- **Usage records:** Simmer records which tools are used and any errors, linked to your account.

The [privacy policy](https://simmerchef.app/privacy) covers what is kept, for how long, and how to delete it. The [terms](https://simmerchef.app/terms) cover using Simmer.

## If something doesn't work

- **It can't connect:** check that your Simmer account is approved.
- **It can read but not save:** the connection is read-only. Change it under **Profile > Connected assistants**, then start a new chat.
- **It says it was disconnected:** connect the server again.
- **An import failed:** the link must be public. You can also paste the recipe's text into the chat and ask for a preview.

Recipes and imports can contain mistakes. Check amounts, temperatures and allergens before you cook.

## Support

Email [hello@simmerchef.app](mailto:hello@simmerchef.app) with questions, problems or security concerns. Please don't send passwords or access tokens.

## License

The files in this plugin are under the [MIT License](LICENSE), except the Simmer name and icon. The Simmer service has its own [terms](https://simmerchef.app/terms).
