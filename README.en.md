# OtherGame Connect · Game development with MCP and CLI

[中文](README.md) · [Setup](https://www.othergame.cn/connect) · [CLI and MCP reference](https://www.othergame.cn/app/engine-docs/api/agent) · [Play Crazy Robots](https://www.othergame.cn/games/game_504566328ad6d134c14834e4512b8d55)

OtherGame Connect lets an AI coding assistant inspect scenes, edit scripts and playtest 2D and 3D projects in OtherGame Studio. This repository contains documentation and example prompts. Get the desktop connector from OtherGame. The engine source and game project are outside this repository.

![An early build running in OtherGame Studio](assets/studio.jpg)

## Connect a test project

1. [Download the desktop software](https://www.othergame.cn/download), open a new 2D test project in Studio, keep it open and authorize Connect on this device.
2. Choose your client in the Connect setup panel. Use Codex-Setup for Codex or follow Client-Setup for another supported client. Merge the locally generated MCP settings while preserving existing servers.
3. Ask the assistant to list available projects and wait for you to select the project and editor instance. Verify the name and version before editing.

The local server uses stdio. Connect generates the executable and workspace paths for each device. Start with `othergame.connection.list`, bind the selected target with `othergame.connection.bind`, then verify it with `othergame.project.inspect`.

### Optional macOS CLI check

Adjust the path for your installation. Keep project details private.

```sh
OG="/Applications/OtherGame Connect.app/Contents/Resources/connector/othergame"
"$OG" --version
"$OG" --help
"$OG" project list --json
```

## Three example prompts

Run one at a time in a test project. Review each result before proceeding. Keep publishing disabled.

> Add a player and a chasing enemy using simple shapes. Enable WASD movement. Start a playtest and compare the player coordinates before and after holding D for 24 frames. Show the viewport.

> Swing an axe automatically in melee range. Drop gears on enemy defeat. After one wave, open a shop and let the player buy a second axe. Check the inventory and gear balance after returning to combat.

> In an isolated test scene, use three fixed cards in blue, purple, blue order. Keep all backs identical until each flip starts. Reveal from left to right. Show purple light only as the middle card turns. Capture the deal, the second flip and the final state. Leave currency and saved progress untouched.

![A test build with a premature glow on the right card](assets/card-test.jpg)

The red arrow marks a premature rarity cue in a test build. See the [development notes and gameplay clip in Chinese](https://zhuanlan.zhihu.com/p/2116939721708523855). Keep credentials and local configuration private. Check your AI provider's pricing before running tasks.
