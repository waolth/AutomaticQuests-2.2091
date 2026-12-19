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

## Installation (Windows)

1. Make sure you have **Geometry Dash 2.2091** and **Geode v6.1.0** (or newer 6.x) installed.
2. Download `waolth.automaticquests.geode` from the **Releases** page (or build artifacts).
3. Copy `waolth.automaticquests.geode` into your Geode mods folder:
   ```text
   C:\Program Files (x86)\Steam\steamapps\common\Geometry Dash\geode\mods\
   ```
   *(If you previously installed an older version of `glow12.automaticquests.geode`, remove it to avoid duplicate hooks.)*
4. Launch Geometry Dash.

## Building from Source

Make sure you have the [Geode CLI](https://docs.geode-sdk.org/getting-started/geode-cli/) and **Geode SDK v6.1.0** installed, then run:

```bash
geode build
```

## Credits

- **Original Author**: **glow12** — [glow13/AutomaticQuests](https://github.com/glow13/AutomaticQuests)
- **Geode v6.1.0 / GD 2.2091 Fork Maintainer**: **[waolth](https://github.com/waolth)**
- Built with the [Geode SDK](https://geode-sdk.org/)
