# DefinitivTim's Tab Tailor: development notes

Mod ID `tabtailor`, current version 1.0.2. Minecraft 1.21.1, NeoForge 21.1.264 or newer, client only.
Code by Claude (Anthropic). Idea, requirements, design decisions and all in-game testing by DefinitivTim.

These notes were started with version 1.0.2. The entries for 1.0.0 to 1.0.2 were written afterwards from the
changelog and the commit history. New versions get their entry when they are made: what changed, why, and how it was
tested.

## Build

- Gradle with NeoForge ModDev (`./gradlew build`), jar in `build/libs/`. Every push is also built by GitHub Actions.
- Versions, mod name and description live in `gradle.properties`. `src/main/templates/META-INF/neoforge.mods.toml`
  is filled from there at build time.
- Unlike the other DefinitivTim mods there are no stubs: Gradle compiles against the real Minecraft and NeoForge,
  plus the EMI API as `compileOnly` (optional at runtime).

## Overview

| Package | Purpose |
|---|---|
| `config` | Reads `config/tabtailor/` (`tabtailor.json`, `tabs/*.json`, JSON with comments), writes the default and example files, collects problems for the log and `/tabtailor reload` |
| `core` | Applies the config: tab contents (`TabContentProcessor`, `Selector`), order and hiding (`TabOrdering`), titles, icons and looks (`TabOverrides`), sections (`SectionLayout`), new tabs (`NewTabRegistrar`) |
| `client` | Section header rows and side bar on the creative screen (`SectionScreenHelper`), header images, tab looks, commands |
| `client.editor` | In-game editor: tab list, section editor, style editor, color picker |
| `mixin` | Vanilla hooks, required |
| `compat` | Support for other mods, optional |

## How it works

- `CreativeModeTabsMixin` hooks `buildAllTabContents`: right after Minecraft fills the normal tabs and before the
  search tab is built, `TabContentProcessor.process` rewrites the contents. Search therefore knows about moved items.
- `CreativeModeTabRegistryMixin` filters and sorts `getSortedCreativeModeTabs`, the list the creative screen pages are
  built from. Search, hotbar, inventory and operator tabs stay on every page.
- `CreativeModeTabMixin` replaces title, icon, background, label color, slot color and scroll bar per tab.
- `CreativeModeInventoryScreenMixin` draws section headers and the side bar, and ignores clicks on header rows.
- Sections are padding: every section starts on a new row of 9, a titled section gets an empty row for its header.
  If another mod changes the item grid of a tab afterwards, the grid is padded again. If that keeps happening, the
  sections of that tab are skipped and the log says so.
- New tabs (`"new_tab": true`) are registered in the creative tab registry event, so they need a game restart.
  Everything else is rebuilt by `/tabtailor reload`.

## Support for other mods

All in `tabtailor.compat.mixins.json`: `"required": false`, `defaultRequire 0`, every mixin `@Pseudo` with
`remap = false`. If a mod is missing or its internals change, the mixin does nothing and the game starts normally.
The mods keep their own licenses, Tab Tailor contains none of their code.

| Mixin | Mod | Effect |
|---|---|---|
| `FoundationSideTabsMixin` | Let's Do (Foundation) | Side tabs off in tabs that have a Tab Tailor file |
| `VanillaBackportBundledTabsMixin` | Vanilla Backport | Bundled tabs off in those tabs |
| `SimulatedCreativeTabMixin` | Create Simulated / Aeronautics | Own section banners off where Tab Tailor changes the contents |
| `PropulsionCreativeTabRendererMixin` | Create Propulsion | Same |
| `FlightCreativeTabSectionRendererMixin` | Create Flight Control | Same |
| `RemiCreativeModeTabManagerMixin` | REMI | Uses Tab Tailor's order and hidden tabs, re-reads contents after reload |

EMI: `TabTailorEmiPlugin` keeps EMI's panels clear of the section side bar.

# 1.0.2 (2026-11-22): new name and logo

- Shown as "DefinitivTim's Tab Tailor" in the mod list (`mod_name` in `gradle.properties`). Mod ID, config folder and
  commands are unchanged, so existing configs keep working.
- New logo with pixel lettering, `logoBlur=false` so the mod list does not blur it.
- Why: same naming scheme as the other DefinitivTim mods.
- No changes to features or config files.
- Tested: in game by DefinitivTim in his modpack Farbound.

# 1.0.1 (2026-10-27): side bar follows the active section

- `SectionScreenHelper`: when the active section changes (by scrolling the item grid), the side bar scrolls so that
  section stays visible. Manual scrolling of the bar still works.
- Why: in tabs with more than 5 sections the highlighted slot could be outside the visible part of the bar.
- Tested: in game by DefinitivTim in his modpack Farbound.

# 1.0.0 (2026-10-27): first public release

- Feature list: see `CHANGELOG.md`. Version numbering started again at 1.0.0 with the first public release.
- Tested: in game by DefinitivTim in his modpack Farbound.
