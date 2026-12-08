# Changelog

## 1.2.1 — 2026-12-08

### Added

- `recipes.excludedRecipeBlocks` accepts `modid:*` to exclude every block of a mod, and `!modid:*` to exclude every block not from that mod. `!minecraft:*` keeps automatic recipes vanilla-only for block ingredients.
- `recipes.excludedRecipeBlocks` also accepts exact item IDs, such as `minecraft:nether_star`. When an excluded item empties a tier's core tag, the recipe falls back to the common core.

## 1.2 — 2026-10-14

### Added

- Forge 1.20.1 port of Instanced Not Infinite.

### Fixed

- Jade integration failing to initialize on dedicated servers.
