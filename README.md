<div align="center">

# DotA 1 Hero & Item Guide

**An offline guide for DotA Allstars (Warcraft III) map 6.85k**

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6)
![Map](https://img.shields.io/badge/DotA%20Allstars-6.85k-8B0000)
![Heroes](https://img.shields.io/badge/heroes-112-B8860B)
![Items](https://img.shields.io/badge/items-138-2E8B57)

Skill builds, item builds and tips for every hero, plus a full item and shop reference, all in one desktop app.

</div>

> **Note:** This guide is for **DotA 1** (DotA Allstars for Warcraft III), map version **6.85k**. It is not a Dota 2 guide.

<!-- Add a screenshot of the app here, e.g. ![DotA Guide](docs/screenshot.png) -->

---

## Contents

- [Features](#features)
- [Getting started](#getting-started)
- [The main window](#the-main-window)
- [Hero guides](#hero-guides)
- [Items](#items)
- [Basics & Shops](#basics--shops)
- [Searching and filtering](#searching-and-filtering)
- [Navigation and shortcuts](#navigation-and-shortcuts)
- [Menu reference](#menu-reference)
- [Customizing the guide](#customizing-the-guide)
- [Troubleshooting](#troubleshooting)
- [Credits](#credits)

---

## Features

- **112 heroes**: the full 6.85k roster, each with a step-by-step guide.
- **138 items**: price, shop, recipe, build tree and the heroes that use each one.
- **Every shop**: what each shop sells and where to find it.
- **Skill build for every level, 1 to 25**, with the reasons behind each choice.
- **Item build for each phase of the game**, with gold totals.
- **Ability details** from the 6.85k map, with values for every level.
- **Linked pages**: click any hero, item or shop on a page to jump to it.
- **Fast search and filters** by attribute, role, attack type or shop.
- **Works offline.** No internet connection or account needed.

---

## Getting started

### Requirements

- Windows 10 or Windows 11 (64-bit)
- [Microsoft Visual C++ Redistributable (x64)](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist). Most PCs already have it.

### Install and run

1. Download the latest release ZIP from the **[Releases](../../releases)** page.
2. Extract it to any folder, for example `C:\Games\DotaGuide`.
3. Make sure the **`Data`** folder is in the same folder as **`DotaGuide.exe`**:
   ```
   DotaGuide\
   ├── DotaGuide.exe
   └── Data\
   ```
4. Double-click **`DotaGuide.exe`**.

The app opens on the **Home** page, which shows all heroes grouped by attribute (Strength, Agility, Intelligence). Click any portrait to open that hero's guide.

> **Tip:** To share the guide with a friend, give them `DotaGuide.exe` **and** the `Data` folder. The app does not work without the `Data` folder.

---

## The main window

```
┌───────────────────────────┬──────────────────────────────────────────┐
│ [Heroes] [Items] [Basics] │                                          │
│ ┌───────────────────────┐ │                                          │
│ │ Search...             │ │                                          │
│ └───────────────────────┘ │            Guide page                    │
│ ┌───────────────────────┐ │                                          │
│ │ Filter            ▼   │ │   (hero guide, item details, shop,       │
│ └───────────────────────┘ │    or the Home page)                     │
│  Name             Info    │                                          │
│  ▣ Anti-Mage      AGI     │                                          │
│  ▣ Axe            STR     │                                          │
│  ▣ ...                    │                                          │
└───────────────────────────┴──────────────────────────────────────────┘
```

| Area | What it does |
|---|---|
| **Tabs** | Switch between **Heroes**, **Items** and **Basics & Shops**. |
| **Search box** | Type to narrow the list as you type. |
| **Filter** | Show only one group, such as Agility heroes or one shop's items. |
| **List** | Click an entry to open its page on the right. |
| **Guide page** | The guide itself. Blue names are links to other pages. |

---

## Hero guides

Pick a hero from the **Heroes** tab or the Home page. Each hero page follows the same four steps:

### 1. Abilities
- Hero portrait, DotA 1 name, attribute, attack type and roles
- Base attributes
- All four abilities (three skills and the ultimate) with their in-game description and values for every level

### 2. Skill build (levels 1 to 25)
- A **grid** that shows which ability to level at each level
- A **level-by-level list** you can follow during a game
- **Why** the build is done in that order

### 3. Item build by game phase

| Phase | When |
|---|---|
| **Starting items** | Buy these when the game starts |
| **Early game** | Levels 1 to 6 |
| **Mid game** | Levels 7 to 15 |
| **Late game** | Levels 16 to 25 |
| **Situational** | Buy these when the match calls for them |

Each phase lists its gold total and how to put each item together. Click any item to see its full details.

### 4. Tips
Practical advice for playing the hero well.

---

## Items

Open the **Items** tab to browse all 138 items. The list shows each item's **total cost**.

Each item page shows:
- **What it does**: stats, passives and active abilities
- **Where to buy it**: base shop, Secret Shop or Side Lane Shop
- **Build tree**: every component and the shop that sells each one
- **Buy order**: a suggested order for buying the parts
- **Upgrades into**: the items this one is used to build
- **Used by**: the heroes whose guides recommend it

> **Tip:** Use the **Filter** to list only one shop's stock, for example only the **Secret Shop** or only the **Side Lane Shops**.

---

## Basics & Shops

New to DotA 1, or need a refresher? Open the **Basics & Shops** tab, or choose **Go → Basics & shops**.

- **Basics: buying & recipes** (start here): how buying works, how recipes combine, the phases of a game, laning basics and common in-game commands.
- **Every shop**: the vendor's name, where to find it on the map and everything it sells. Includes the base shops, the recipe shops, the Black Market, the Secret Shop and the Side Lane Shops.

---

## Searching and filtering

The search box and filter work together and update the list as you type.

**Heroes:** search by English name, DotA 1 name or role. For example `magina`, `pudge` or `stun`.

Hero filters:

| Group | Options |
|---|---|
| Attribute | Strength, Agility, Intelligence |
| Attack type | Melee, Ranged |
| Role | Carry, Support, Initiator, Disabler, Nuker, Pusher, Jungler, Escape, Durable |

**Items:** search by name or stat, for example `boots`, `armor` or `mana`. Filter by shop.

**Basics & Shops:** search by topic, shop name or vendor.

> **Tip:** Press **Ctrl+F** to jump to the search box from anywhere, then **↓ (Down arrow)** to move into the results list.

---

## Navigation and shortcuts

The app keeps a history of the pages you open, like a web browser.

| Shortcut | Action |
|---|---|
| **Ctrl+F** | Go to the search box |
| **↓** (in the search box) | Move to the results list |
| **Alt+←** or **Backspace** | Back to the previous page |
| **Alt+→** | Forward |
| **F5** | Reload the guide data and pictures |

When you click a link on a page (for example an item on a hero page), the app switches to the right tab and selects that entry in the list.

---

## Menu reference

| Menu | Item | Action |
|---|---|---|
| **File** | Open Data folder | Opens the folder with the guide text files |
| | Open Images folder | Opens the folder with portraits and icons |
| | Reload data (F5) | Loads any changes you made to the files |
| | Exit | Closes the app |
| **Go** | Home | The Home page with all hero portraits |
| | Basics & shops | The beginner's guide to buying and recipes |
| | Back / Forward | Move through your history |
| | Search (Ctrl+F) | Go to the search box |
| **Help** | How to add hero & item pictures | Explains how picture files are named |
| | About | Version and number of heroes, items and shops |

---

## Customizing the guide

All guide text and pictures are plain files in the `Data` folder, so you can change them yourself. After saving any change, press **F5** in the app to see it.

### Edit the text
Choose **File → Open Data folder** and open the files with Notepad or any text editor (save as UTF-8):

| File | Contents |
|---|---|
| `heroes_str.txt` | Strength heroes |
| `heroes_agi.txt` | Agility heroes |
| `heroes_int.txt` | Intelligence heroes |
| `items.txt` | Items |
| `shops.txt` | Shops, vendors and locations |
| `basics.html` | The Basics page |

### Add or replace pictures
Choose **File → Open Images folder** and drop in a PNG, JPG, GIF or BMP file with the right name:

```
img\heroes\<hero id>.png              e.g. antimage.png
img\abilities\<hero id>_<1-4>.png     e.g. antimage_2.png  (Blink)
img\items\<item id>.png               e.g. power_treads.png
```

If a picture is missing, the app shows a colored placeholder icon instead, so the guide still works.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| The right panel says data is missing | Put the `Data` folder in the same folder as `DotaGuide.exe`. |
| The app does not start and mentions a missing DLL (for example `mfc140u.dll`) | Install the [Microsoft Visual C++ Redistributable (x64)](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist). |
| My changes to a text file or picture don't show | Press **F5** to reload. |
| A hero or item shows a plain colored icon | Its picture file is missing. See [Add or replace pictures](#add-or-replace-pictures). |

---

## Credits

- Game data comes from the **DotA v6.85k Allstars** map.
- Hero, ability and item artwork belongs to **Blizzard Entertainment**, **IceFrog**, **DracoL1ch** and the DotA community, and is included for personal, non-commercial use only.
- Skill orders, item builds and tips are strategy advice. They are valid in 6.85k, but they are not the only way to play.

## ❤️ Support This Project

If you find this project useful, please consider supporting its continued development.

### 💰 Cryptocurrency Donations

You can support this project using USDT:

| Network | Cryptocurrency | Wallet Address |
|---|---|---|
| TRON (TRC-20) | USDT | `TQTg6FQaV76rBvVmccnGA2h1jHqmxxfjNP` |
| Ethereum (ERC-20) | USDT | `0xa0abf0c6e07bf2d9749d89d037d74220908321c4` |

**Important:** Please ensure you select the correct network when sending donations. Sending funds through an unsupported network may result in permanent loss.

### ⭐ Other Ways to Support

- ⭐ Give this repository a Star.
- 🔀 Share this project with other developers.
- 🐛 Report bugs and suggest improvements.
- 🤝 Contribute code through Pull Requests.
- 📢 Help spread the word about this project.

**Thank you for supporting open-source development!**

Your generosity makes a difference. ❤️