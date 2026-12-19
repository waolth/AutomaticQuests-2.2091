# Automatic Quests (Geode v6.1.0 Fork)

> **Unofficial fork** updated for **Geode v6.1.0** and **Geometry Dash 2.2091** by **[waolth](https://github.com/waolth)**.
>
> All credit for the original mod goes to **glow12** ([glow13/AutomaticQuests](https://github.com/glow13/AutomaticQuests)).

Have you ever forgotten to claim a completed quest, collected a bunch of rewards, and realized you missed out on progress toward the next quest? This Geometry Dash mod fixes that by claiming your quests automatically!

## How It Works

When you complete a quest, **Automatic Quests** automatically claims it and adds the rewarded diamonds to your profile. The quest notification bar also transitions to preview your next upcoming quest (or the time remaining until new quests appear), so you can immediately keep making progress without opening the quest menu.

## Features & Settings

- **Auto-Claim Quests**: Automatically claims completed quests and queues the next one.
- **Diamond Collection Effect**: Displays quest diamond rewards on the *New Best* and *Level Complete* screens.
- **Upcoming Quest Preview**: Shows the next quest (or countdown timer) inside the quest notification bar.
- **Customizable Notification Duration**: Adjust how long the quest notification bar stays visible (2.0s – 6.0s).
- Every feature can be individually toggled in the Geode mod settings.

## Compatibility

- **Geometry Dash**: `2.2091`
- **Geode**: `v6.1.0`
- **Platforms**: Windows, macOS (Intel & Apple Silicon), Android (32-bit & 64-bit)
  - *Note: iOS 2.2091 support is temporarily disabled until `geode-sdk/bindings` adds the missing iOS bindings (`GameLevelManager::getGJChallenges` and `AchievementNotifier::achievementDisplayFinished`).*

## Installation

1. Make sure you have **Geometry Dash 2.2091** and **Geode v6.1.0** (or newer 6.x) installed.
2. Download the multi-platform `waolth.automaticquests.geode` file from the [Releases](https://github.com/waolth/AutomaticQuests-2.2091/releases/latest) page.
3. Remove any older `glow12.automaticquests.geode` to avoid conflicts.
4. Install the mod for your platform:
   - **Windows**: Copy `waolth.automaticquests.geode` into:
     ```text
     C:\Program Files (x86)\Steam\steamapps\common\Geometry Dash\geode\mods\
     ```
   - **macOS**: Copy `waolth.automaticquests.geode` into your `Geometry Dash/geode/mods/` folder.
   - **Android (32-bit & 64-bit)**: Copy `waolth.automaticquests.geode` into your Geode `mods` folder (or install it from file via the Geode menu).
5. Launch (or restart) Geometry Dash.

## Building from Source

Make sure you have the [Geode CLI](https://docs.geode-sdk.org/getting-started/geode-cli/) and **Geode SDK v6.1.0** installed, then run:

```bash
geode build
```

## Issues

For bugs related to this fork, please open an issue on [waolth/AutomaticQuests-2.2091/issues](https://github.com/waolth/AutomaticQuests-2.2091/issues).

## Credits

- **Original Author**: **glow12** — [glow13/AutomaticQuests](https://github.com/glow13/AutomaticQuests)
- **Geode v6.1.0 / GD 2.2091 Fork Maintainer**: **[waolth](https://github.com/waolth)**
- Built with the [Geode SDK](https://geode-sdk.org/)
