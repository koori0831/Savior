# Savior

Unity DevLab project code archive for portfolio review.

The original `DevLab_Savior` repository is private, so this repository contains a cleaned public snapshot of the C# code I worked on. Unity scenes, prefabs, imported packages, project settings, and media assets were intentionally omitted.

## Source

- Original project: `D:\UnityProject\DevLab_Savior`
- Contribution author filter: `koori0831`
- Snapshot date: 2026-05-07
- Code root: `Source/Assets`
- Files included: 46 C# files

## Main Contributions

- Player loop: movement input, attack event routing, experience pickup, level-up flow, game-over handling, and player control lock/unlock.
- Card system: level-up card spawning, animated card selection/deletion, card container integration, and stop-game events while choosing upgrades.
- Core architecture: ScriptableObject event channels, generic event bus, notify values, singleton helpers, serializable dictionaries, and object pooling.
- UI flow: game start, game over popup, timer UI, UI manager, fade scene transitions, pause/settings helpers, and leaderboard UI integration.
- Gameplay integration: bullet behavior, camera tracking, window movement interactions, shield cards, enemy speed modifiers, and shared input assets.

## Layout

```text
Source/
  Assets/
    01.Scripts/
      Core/
      koori/
      Chipmunk/
      EJY/
      JES/
      Tild/
    99.Settings/
      Input/
```

The directory structure mirrors the original Unity project paths so namespaces and scene references remain easy to trace.
