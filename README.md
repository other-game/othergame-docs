<p align="center">
  <a href="README.en.md"><b>English</b></a> &nbsp; · &nbsp; <a href="https://www.othergame.cn/"><b>游戏广场</b></a> &nbsp; · &nbsp; <a href="https://www.othergame.cn/download"><b>下载客户端</b></a> &nbsp; · &nbsp; <a href="https://www.othergame.cn/connect"><b>连接 AI 助手</b></a>
</p>

<a href="https://www.othergame.cn/"><img src="assets/showcase-zh.jpg" width="100%" alt="OtherGame · 用 AI 做游戏，点击进入社区创作广场"></a>

<table>
  <tr>
    <td width="33%" align="center">
      <a href="https://www.othergame.cn/games/game_f5a64f9857030b310c7fb430f9387d41"><img src="assets/zero-g.gif" width="100%" alt="加速冲过霓虹赛道"></a><br>
      <a href="https://www.othergame.cn/games/game_f5a64f9857030b310c7fb430f9387d41"><b>▶ 零重力竞速</b></a>
    </td>
    <td width="33%" align="center">
      <a href="https://www.othergame.cn/games/game_504566328ad6d134c14834e4512b8d55"><img src="assets/robots.gif" width="100%" alt="在弹幕中突破包围"></a><br>
      <a href="https://www.othergame.cn/games/game_504566328ad6d134c14834e4512b8d55"><b>▶ 疯狂机器人</b></a>
    </td>
    <td width="33%" align="center">
      <a href="https://www.othergame.cn/games/game_cdf72d54b13309b01f671413d1ad0a0a"><img src="assets/red-runner.gif" width="100%" alt="跳过断崖，空中吃金币"></a><br>
      <a href="https://www.othergame.cn/games/game_cdf72d54b13309b01f671413d1ad0a0a"><b>▶ 红色跑酷</b></a>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center">
      <a href="https://www.othergame.cn/games/game_63fee74ea57a0dd143fa6159e81d48a4"><img src="assets/nodulus.gif" width="100%" alt="翻转连杆，四步抵达绿色终点"></a><br>
      <a href="https://www.othergame.cn/games/game_63fee74ea57a0dd143fa6159e81d48a4"><b>▶ 连杆解密旋转</b></a>
    </td>
    <td width="33%" align="center">
      <a href="https://www.othergame.cn/games/game_782a7b591631a8eccca501f8a347bc00"><img src="assets/night-ace.gif" width="100%" alt="同花连续计分，结算 28,036 分"></a><br>
      <a href="https://www.othergame.cn/games/game_782a7b591631a8eccca501f8a347bc00"><b>▶ 夜场王牌</b></a>
    </td>
    <td width="33%" align="center">
      <a href="https://www.othergame.cn/games/game_e757a26839a59e68e70663c188fed210"><img src="assets/db12.gif" width="100%" alt="跑车亮起前灯，驶入光轨"></a><br>
      <a href="https://www.othergame.cn/games/game_e757a26839a59e68e70663c188fed210"><b>▶ DB12 · 光影与疾速</b></a>
    </td>
  </tr>
</table>

<p align="center"><b>点动图，直接在浏览器里玩</b></p>

## 在 OtherGame 里做一款自己的游戏

OtherGame 是一款支持 2D 和 3D 的游戏引擎。通过 **OtherGame Connect**，你可以让 AI 助手在 Studio 里读场景、改脚本、启动试玩，再把游戏链接发给朋友。

1. **打开项目**　[下载客户端](https://www.othergame.cn/download)，在 Studio 新建一个 2D 测试项目，保持编辑器打开。
2. **连接助手**　启动 Connect 并完成本机授权。在「安装与帮助」里选择客户端。Codex 使用 Codex-Setup，其他支持的客户端按 Client-Setup 操作。
3. **核对目标**　把下面这段发给 AI 助手，确认游戏和编辑器实例都选对了。

> 列出可连接的 OG 项目。等我选定后，绑定对应的项目和实例，复述项目名与版本。先不要修改场景或保存。

<details>
<summary><b>MCP / CLI 接入细节与 macOS 自检命令</b></summary>

仅合并 Connect 在当前设备生成的配置，保留已有的其他 MCP 服务。

MCP 使用本地 stdio。连接前只看到连接工具是正常的。可依次使用 `othergame.connection.list`、`othergame.connection.bind` 和 `othergame.project.inspect` 核对目标。网页 /connect 用于查看接入说明。实际启动命令及工作区路径由本机安装生成。

### 可选的 macOS CLI 自检

按实际安装位置调整路径。Windows 用户使用安装目录中的对应启动器。请勿将项目列表的原始输出贴入公开讨论。

```sh
OG="/Applications/OtherGame Connect.app/Contents/Resources/connector/othergame"
"$OG" --version
"$OG" --help
"$OG" project list --json
```

</details>

## 跟着《疯狂机器人》试做三个玩法

每次给 AI 助手发一段提示词，先看试玩结果，再加下一步。

**移动。** 在空场景里先用色块占位。

> 在刚才确认的测试项目里放一个玩家和一个敌人。WASD 控制移动，敌人向玩家靠近。启动试玩，记录按住 D 键 24 帧前后的玩家坐标，给我看画面。不要发布。

**战斗。** 先跑通一波。

> 玩家靠近敌人时自动挥斧。敌人被击败后掉落齿轮。打完一波进商店，可以买第二把同款战斧。返回战斗，核对齿轮余额和装备栏。

**抽卡。** 可以单独做一张测试场景，快速排查动画问题。

> 用固定的蓝、紫、蓝三张测试卡，不消耗正式货币、不写存档。三张背面起初完全一样，从左到右依次翻开。第二张开始翻转时才亮紫光，不要把它调到最后。分别截取发牌、第二张翻转和全部翻开的画面。

<details>
<summary><b>看开发过程 · 为什么卡还没翻开，玩家就知道哪张最好？</b></summary>

![早期四波版本在 OG Studio 内的试玩画面](assets/studio.jpg)

早期版本先用四波敌人测试移动和自动攻击。调抽卡时，我们又单独做了一个开包场景，省去每次重新打怪的时间。

![右侧卡背提前发光，红箭头标出需要修正的位置](assets/card-test.jpg)

右侧卡背提前发光，结果就没了悬念。改完以后，只有轮到那张牌时才会亮起专属颜色。

</details>

[看开发复盘与 10 秒实机视频 ↗](https://zhuanlan.zhihu.com/p/2116939721708523855)

---

本仓库提供使用文档和示例提示词。请在测试项目中操作，保存后重开验证。发布需单独确认。请勿公开凭据、本机配置或私有项目数据。模型费用以所用服务的套餐为准。

<sub>展示片段经裁切与转码。《零重力竞速》由 Dawn 创作，《疯狂机器人》由毁灭博士创作，《红色跑酷》由金秀制作。Red Runner · <a href="https://github.com/BayatGames/RedRunner">Bayat Games</a> · <a href="https://bayat.itch.io/platform-game-assets">美术素材</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></sub>

<sub>《连杆解密旋转》由青萍居士创作，原作 <a href="https://github.com/Hyperparticle/nodulus">Nodulus</a>（Dan Kondratyuk）。《夜场王牌》由毁灭博士创作，动图取自制作期计分回放。《DB12 · 光影与疾速》由 Dawn 创作。</sub>
