# Custom Memory Categories

Guidance on creating and managing custom memory categories beyond the defaults.

## Default Categories

Emm comes with 9 predefined categories: health, travel, work, food, shopping, entertainment, news, notes, personal. These can be deleted or added to by the user or by an AI agent, and are available to all the user's AI agents automatically.

## Creating Custom Categories

Use the `memory_create_type()` tool to create a new category:

```
memory_create_type(
  type_name="recipes",
  display_name="My Recipes",
  description="Cooking recipes and meal ideas I want to remember",
  emoji="chef_hat",
  keywords=["recipe", "cooking", "meal", "dish"]
)
```

Every tool that takes a category accepts both forms of its name: the **short form** (`recipes`) and the storage form (`memory_recipes`). Prefer the short form.

**Sharing.** By default a new category is **shared with all of the user's connected agents** (the user can flip this default in Settings → Memory access). For sensitive data other agents shouldn't see, pass `sharing="creator_only"` to create a category only this connection can access. The response's `sharing` field tells you which mode applied.

**The name-shaped fields on the `memory_types()` response.** Each category row carries `name` (the short form, e.g. `recipes`), `id_prefix` and `type_name` (both the storage form, e.g. `memory_recipes`, which IDs start with) and `display_name` (the label, e.g. `My Recipes`). Use `name` when you call a tool — `memory_save`, `memory_search` with `in <type>: …`, `memory_create_type`, `memory_delete_type` — and `display_name` when you mention the category to the user.

Category descriptions should be non-overlapping to the extent possible, so that auto-categorization works well.

**Note:** The default categories already have detailed disambiguation rules in their descriptions. For example, the News category specifies "WHAT you read, follow, subscribe to — NOT your job duties" and the Travel category specifies "Business trips are TRAVEL — NOT entertainment events." Use `memory_types()` to see these descriptions — they're worth reading to understand how auto-categorization decides where to put new memories. When creating custom categories, write similarly clear descriptions with explicit boundaries.

## Auto-Creation via Save

When you save a memory to a non-existent category, it will be automatically created:

```
memory_save(memory_type="projects", content="Project X deadline is March 15th")
```

This auto-creates the `projects` category (stored as `memory_projects`) if it doesn't exist. `memory_type="memory_projects"` names the same category.

## Privacy Rules

- New custom categories (explicitly created or auto-created via save) are **shared with all of the user's connected agents by default**
- The user controls this default in **Settings → Memory access** (`all` vs `creator_only`); when set to creator-only, new categories are private to the connection that created them
- `memory_create_type(sharing="creator_only")` creates a private category regardless of the default — use it for sensitive data
- Default categories are available to all the user's AI agents automatically
- Access to any existing category can be granted or revoked per agent from the category's detail view in the web app

## Deleting Custom Categories

Use `memory_delete_type()` to remove a custom category that is no longer needed:

```
memory_delete_type(type_name="recipes")
```

Both name forms are accepted, as in `memory_create_type`.

**Requirements:**
- The category must be **empty** — list items with `memory_search(query="in recipes: *")` (or via `memory_get(id="type:memory_recipes")`), then `memory_delete(ids=["memory_recipes:1", ...])` before deleting the type
- Works for both custom and predefined categories
- Write permission is required

## Managing Access

To grant other AI agents access to a custom category:

1. Go to Settings in the web interface
2. Select Trust & Connections
3. Select the AI agent
4. Find the custom category in the access list
5. Toggle access on/off
