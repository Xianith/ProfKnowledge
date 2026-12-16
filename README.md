<div align="center">

<img src="logo.jpg" alt="ProfKnowledge" width="96">

# ProfKnowledge

**Profession knowledge for every character on your account, shared with your guild.** A World of Warcraft (Retail) addon.

[![Version](https://img.shields.io/badge/version-0.4.0-1f6feb?style=flat-square)](#current-iteration) [![Latest tag](https://img.shields.io/github/v/tag/Xianith/ProfKnowledge?style=flat-square&label=latest%20tag)](../../tags) [![WoW](https://img.shields.io/badge/WoW-Retail%2012.0%20Midnight-f8b700?style=flat-square)](#requirements) [![Status](https://img.shields.io/badge/status-stable-2ea043?style=flat-square)](#current-iteration)
<br>
[![Open issues](https://img.shields.io/github/issues/Xianith/ProfKnowledge?style=flat-square&label=open%20issues)](../../issues) [![Last commit](https://img.shields.io/github/last-commit/Xianith/ProfKnowledge?style=flat-square)](../../commits)

[Download on CurseForge](https://www.curseforge.com/wow/addons/profknowledge) · [Changelog](CHANGES.txt) · [Report a bug](../../issues/new)

</div>

## What it is

ProfKnowledge tracks **profession knowledge** across all characters on your account and automatically **syncs it with guild members** who also have the addon, so you always know which alt or guildie can craft what.

### Account-wide knowledge tracking
- Scans your professions automatically when you open a crafting window
- Tracks knowledge spent and unspent, skill levels, and specialization tree progress for every character
- Covers all 11 primary professions plus Cooking and Fishing

### Summary window
- A portrait-style frame, matching Blizzard's `ProfessionsBookFrame`, with all your characters and guild members in a grid
- Knowledge spent and unspent per profession per character, with profession icons and class colors
- Filter by profession from the dropdown in the title bar
- Opens from a **PK** tab on the Professions Book
- Import and export your data as text strings

### Spec Tree Overlays
Color-coded overlays on profession specialization tree nodes showing your alts' progress at a glance:

- **Purple circle** -- Node is fully maxed on at least one alt
- **Blue circle + rank number** -- At least one alt has partial progress; shows the highest rank across all alts below the node
- **Green circle** -- Node is purchased (first point) on an alt but has no additional ranks
- **Orange rank number** -- The character you're currently viewing is your top-ranked (or tied) character for that node; replaces Blizzard's green number

Hover over any highlighted node to see a tooltip breakdown of every alt's rank on that node.

### Crafting orders
- When you pick a recipe on the crafting order form, a panel lists the alts and guild members who can craft it
- Each crafter shows online or offline status, class color, skill level and quality tier
- Click a name to fill the **To:** field on the order

### Auction House reminder
- When you're about to buy something an alt or guild member can craft, the buy button gets a 15-second countdown and the top 3 crafters, online or offline
- Works with the default Auction House and Auctionator; turn it off with `/pk guilt`

### Guild sync
Shares profession data with guild members running ProfKnowledge:

- **One exchange on login:** a full sync when you log in, then no background traffic
- **On demand:** opening the PK window or the Professions Book triggers a sync, with a 5-minute cooldown
- **Designated Router (DR) / Backup DR (BDR) election:** addon users are sorted alphabetically; the first becomes DR and the second BDR, with no negotiation needed
- **Version vectors:** only changed data is sent, and newer data always wins
- **Compressed and chunked:** messages over 200 bytes are compressed with LibDeflate, and large payloads are split into chunks to avoid throttling
- Your whole alt roster is shared, and guild data is saved per guild so it survives between sessions

### Public API
Other addons can read ProfKnowledge's data through the global `ProfKnowledgeAPI`: who can craft a recipe or item, characters by profession, specializations, and a callback when data updates.

## Installation

1. Download and extract into your `Interface/AddOns/` folder, or install it from [CurseForge](https://www.curseforge.com/wow/addons/profknowledge)
2. The folder should be named `ProfKnowledge`
3. Log in and open any profession window: your data is scanned automatically
4. Click the **PK** tab on the Professions Book to see the summary, or type `/pk`

## Slash commands

| Command | Description |
|---------|-------------|
| `/pk` | Toggle the summary window |
| `/pk help` | Show all available commands |
| `/pk scan` | Re-scan the current character's professions |
| `/pk list` | List all tracked characters in chat |
| `/pk export` | Export all character data to a copyable text window |
| `/pk import` | Import character data from an export string |
| `/pk delete <name>` | Remove a character from tracking |
| `/pk guild` | Show guild sync status (role, online users, roster size) |
| `/pk sync` | Ask the guild for a sync |
| `/pk guildsync` | Turn guild sync on or off |
| `/pk guilt` | Turn the Auction House reminder on or off |
| `/pk debug` | Toggle debug messages |

## Requirements

- **World of Warcraft Retail** (Midnight), interface 120000 or 120001
- **Guild membership** for the guild sync features; everything else works without a guild

## Current iteration

| | |
| --- | --- |
| **Version** | 0.4.0 (31 March 2026) |
| **Game version** | Retail, interface 120000 and 120001 (Midnight) |
| **Releases** | 10 tagged releases, v0.1.0 to v0.3.3; v0.4.0 is in the code but not tagged yet |

- **v0.1 (6 March 2026):** account-wide tracking, the summary window and guild sync
- **v0.2 (7 March 2026):** spec tree overlays for guild members, a cleaner summary window, and much less guild traffic
- **v0.3 (7 to 17 March 2026):** the sync overhaul (one exchange on login, then silent), overlay fixes, compatibility with CraftSim and other addons, and taint fixes
- **v0.4 (31 March 2026):** the crafting orders panel, the public API, and the Auction House reminder

The full history is in [`CHANGES.txt`](CHANGES.txt).

## Built with

- **Language:** Lua, plus XML for the library manifest
- **Game APIs:** WoW addon API, Blizzard's professions and crafting order frames, `EventRegistry`
- **Packaging:** the CurseForge packager (`.pkgmeta`)
- **Built with:** [Claude Code](https://claude.com/claude-code)

## Libraries Used

ProfKnowledge bundles the following libraries (fetched automatically by the CurseForge packager via `.pkgmeta`):

| Library | Purpose |
|---------|---------|
| [LibStub](https://www.curseforge.com/wow/addons/libstub) | Library versioning and loading |
| [CallbackHandler-1.0](https://www.curseforge.com/wow/addons/ace3) | Event callback registration |
| [ChatThrottleLib](https://www.curseforge.com/wow/addons/chatthrottlelib) | Outbound chat rate limiting to prevent disconnects |
| [AceSerializer-3.0](https://www.curseforge.com/wow/addons/ace3) | Lua table serialization for addon messages |
| [AceComm-3.0](https://www.curseforge.com/wow/addons/ace3) | Addon-to-addon communication over WoW chat channels |
| [LibDeflate](https://github.com/SafeteeWoW/LibDeflate) | DEFLATE/zlib compression for reducing sync bandwidth |

## SavedVariables

ProfKnowledge stores all data in `ProfKnowledgeDB` (a single SavedVariable shared across all characters):

- `characters` -- Per-character profession data (knowledge, skill levels, spec trees)
- `guildRoster` -- Guild sync data keyed by `"GuildName-RealmName"`
- `discoveredVariants` -- Cached expansion-specific variant skill line IDs
- `settings` -- User preferences (overlay toggle, guild sync toggle, debug mode)

## File Structure

```
ProfKnowledge/
  ProfKnowledge.toc    -- Addon metadata and load order
  Core.lua             -- Bootstrap, events, profession scanning
  Data.lua             -- Profession metadata, constants, expansion mappings
  Storage.lua          -- SavedVariables management, data access helpers
  Comm.lua             -- AceComm/AceSerializer/LibDeflate messaging layer
  Sync.lua             -- DR/BDR election, version vectors, sync protocol
  UI.lua               -- Summary window, spec tree overlays, slash commands
  API.lua              -- ProfKnowledgeAPI for other addons
  Libs/                -- Embedded libraries
    embeds.xml         -- Library load manifest
```

## Feedback

Found a bug or a wrong number on a spec tree? [Open an issue](../../issues/new) with the profession and what you expected to see.

## License

All rights reserved.
