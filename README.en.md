<p align="center">
  <a href="README.md"><b>简体中文</b></a> &nbsp; · &nbsp; <a href="https://www.othergame.cn/"><b>Games</b></a> &nbsp; · &nbsp; <a href="https://www.othergame.cn/download"><b>Download</b></a> &nbsp; · &nbsp; <a href="https://www.othergame.cn/connect"><b>Connect your AI</b></a>
</p>

<a href="https://www.othergame.cn/"><img src="assets/showcase-en.jpg" width="100%" alt="OtherGame · Build games with AI. Open the community gallery."></a>

<table>
  <tr>
    <td width="33%" align="center">
      <a href="https://www.othergame.cn/games/game_f5a64f9857030b310c7fb430f9387d41"><img src="assets/zero-g.gif" width="100%" alt="Boost through a neon circuit"></a><br>
      <a href="https://www.othergame.cn/games/game_f5a64f9857030b310c7fb430f9387d41"><b>▶ ZERO-G</b></a>
    </td>
    <td width="33%" align="center">
      <a href="https://www.othergame.cn/games/game_504566328ad6d134c14834e4512b8d55"><img src="assets/robots.gif" width="100%" alt="Dodge fire and break through"></a><br>
      <a href="https://www.othergame.cn/games/game_504566328ad6d134c14834e4512b8d55"><b>▶ Crazy Robots</b></a>
    </td>
    <td width="33%" align="center">
      <a href="https://www.othergame.cn/games/game_cdf72d54b13309b01f671413d1ad0a0a"><img src="assets/red-runner.gif" width="100%" alt="Leap across gaps for coins"></a><br>
      <a href="https://www.othergame.cn/games/game_cdf72d54b13309b01f671413d1ad0a0a"><b>▶ Red Runner</b></a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center">
      <a href="https://www.othergame.cn/games/game_63fee74ea57a0dd143fa6159e81d48a4"><img src="assets/nodulus.gif" width="100%" alt="Flip the rod to reach the green goal in four moves"></a><br>
      <a href="https://www.othergame.cn/games/game_63fee74ea57a0dd143fa6159e81d48a4"><b>▶ Nodulus</b></a>
    </td>
    <td width="33%" align="center">
      <a href="https://www.othergame.cn/games/game_782a7b591631a8eccca501f8a347bc00"><img src="assets/night-ace.gif" width="100%" alt="A flush scores 28,036 points in a development replay"></a><br>
      <a href="https://www.othergame.cn/games/game_782a7b591631a8eccca501f8a347bc00"><b>▶ Night Ace</b></a>
    </td>
    <td width="33%" align="center">
      <a href="https://www.othergame.cn/games/game_e757a26839a59e68e70663c188fed210"><img src="assets/db12.gif" width="100%" alt="The headlights come on as the DB12 accelerates"></a><br>
      <a href="https://www.othergame.cn/games/game_e757a26839a59e68e70663c188fed210"><b>▶ DB12 · Light & Speed</b></a>
    </td>
  </tr>
</table>

<p align="center"><b>Click a clip to play in your browser</b></p>

## Build your own game in OtherGame

OtherGame is a 2D and 3D game engine. **OtherGame Connect** lets your AI coding assistant inspect scenes, edit scripts and run playtests in Studio. When the game is ready, share a link with friends.

1. **Open a project.** [Download the desktop software](https://www.othergame.cn/download), create a 2D test project in Studio and keep the editor open.
2. **Connect your assistant.** Authorize Connect on this device. Select your client in the setup panel. Use Codex-Setup for Codex or Client-Setup for other supported clients.
3. **Check the target.** Send the following prompt before making changes.

> List the available OtherGame projects. Wait for me to pick one, then bind the selected project and editor instance. Confirm the project name and version before editing or saving anything.

<details>
<summary><b>MCP setup and macOS CLI checks</b></summary>

Merge the locally generated MCP settings while preserving existing servers.

The local server uses stdio. Connect generates the executable and workspace paths for each device. Start with `othergame.connection.list`, bind the selected target with `othergame.connection.bind`, then verify it with `othergame.project.inspect`.

### Optional macOS CLI check

Adjust the path for your installation. Keep project details private.

```sh
OG="/Applications/OtherGame Connect.app/Contents/Resources/connector/othergame"
"$OG" --version
"$OG" --help
"$OG" project list --json
```

</details>

## Try three mechanics from Crazy Robots

Start with simple shapes. Send one prompt at a time and review each playtest before adding the next mechanic.

**Movement**

> Add a player and a chasing enemy using simple shapes. Enable WASD movement. Start a playtest and compare the player coordinates before and after holding D for 24 frames. Show the viewport. Do not publish.

**Combat and upgrades**

> Swing an axe automatically in melee range. Drop gears on enemy defeat. After one wave, open a shop and let the player buy a second axe. Check the inventory and gear balance after returning to combat.

**Card reveals**

> In an isolated test scene, use three fixed cards in blue, purple, blue order. Keep all backs identical until each flip starts. Reveal from left to right. Show purple light only as the middle card turns. Capture the deal, the second flip and the final state. Leave currency and saved progress untouched.

<details>
<summary><b>Behind the scenes · Why could players spot the best card before the reveal?</b></summary>

![An early build running in OtherGame Studio](assets/studio.jpg)

The early build used four waves to test movement and attacks. A separate pack-opening scene let us replay the reveal without fighting through a wave each time.

![A red arrow marks the premature glow on the right card](assets/card-test.jpg)

The glow on the right gave away the best card. We moved the effect to the moment each card begins to turn.

</details>

[Read the development notes and watch the 10-second clip (Chinese) ↗](https://zhuanlan.zhihu.com/p/2116939721708523855)

---

This repository contains guides and example prompts. Use a test project, save and reopen it to verify your changes, and confirm publishing separately. Keep credentials, local configuration and project data private. Check your AI provider’s pricing before running tasks.

<sub>Clips cropped and re-encoded. ZERO-G by Dawn, Crazy Robots by 毁灭博士 and Red Runner by 金秀. Red Runner · <a href="https://github.com/BayatGames/RedRunner">Bayat Games</a> · <a href="https://bayat.itch.io/platform-game-assets">Art assets</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></sub>

<sub>Nodulus by 青萍居士, based on <a href="https://github.com/Hyperparticle/nodulus">Nodulus</a> by Dan Kondratyuk. Night Ace by 毁灭博士 uses a scoring replay from development. DB12 · Light & Speed by Dawn.</sub>
