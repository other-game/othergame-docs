# OtherGame Connect · 用 MCP 和 CLI 做游戏

[English](README.en.md) · [接入指南](https://www.othergame.cn/connect) · [引擎文档](https://www.othergame.cn/app/engine-docs/api/agent) · [在线试玩《疯狂机器人》](https://www.othergame.cn/games/game_504566328ad6d134c14834e4512b8d55)

OtherGame Connect 让 AI 编程助手通过本机 MCP 或 CLI 连接 OtherGame Studio，在 2D / 3D 项目里读场景、改脚本、启动试玩并检查结果。本仓库提供接入说明和提示词示例。连接器由官网分发，引擎源码和示例游戏工程均不在仓库中。

![早期四波版本在 OG Studio 内的试玩画面](assets/studio.jpg)

## 第一次连接

1. [下载客户端](https://www.othergame.cn/download)。打开 Studio，新建一个独立的 2D 测试项目，保持编辑器打开。启动 Connect，在本机完成授权。
2. 在 Connect 的「安装与帮助」选择客户端。Codex 使用配套的 Codex-Setup，其他支持的客户端按 Client-Setup 提示接入。仅合并 Connect 在当前设备生成的配置，保留已有的其他 MCP 服务。
3. 回到 AI 助手，先核对目标。多个工程同时打开时，请指定项目和实例。

> 列出可连接的 OG 项目。等我选定后，绑定对应的项目和实例，复述项目名与版本。先不要修改场景或保存。

MCP 使用本地 stdio。连接前只看到连接工具是正常的。可依次使用 `othergame.connection.list`、`othergame.connection.bind` 和 `othergame.project.inspect` 核对目标。网页 /connect 用于查看接入说明。实际启动命令及工作区路径由本机安装生成。

### 可选的 macOS CLI 自检

按实际安装位置调整路径。Windows 用户使用安装目录中的对应启动器。请勿将项目列表的原始输出贴入公开讨论。

```sh
OG="/Applications/OtherGame Connect.app/Contents/Resources/connector/othergame"
"$OG" --version
"$OG" --help
"$OG" project list --json
```

## 三个可以逐步尝试的需求

以下是根据开发经验整理的示例。每步先看结果，再进入下一步。

**移动。** 在空场景里先用色块占位。

> 在刚才确认的测试项目里放一个玩家和一个敌人。WASD 控制移动，敌人向玩家靠近。启动试玩，记录按住 D 键 24 帧前后的玩家坐标，给我看画面。不要发布。

**战斗。** 先跑通一波。

> 玩家靠近敌人时自动挥斧。敌人被击败后掉落齿轮。打完一波进商店，可以买第二把同款战斧。返回战斗，核对齿轮余额和装备栏。

**抽卡。** 可以单独做一张测试场景，快速排查动画问题。

> 用固定的蓝、紫、蓝三张测试卡，不消耗正式货币、不写存档。三张背面起初完全一样，从左到右依次翻开。第二张开始翻转时才亮紫光，不要把它调到最后。分别截取发牌、第二张翻转和全部翻开的画面。

![测试版中右侧卡背提前发光，红箭头标出需要修正的位置](assets/card-test.jpg)

上图是调试中的版本。右侧卡背在翻开前已经发光。可以对照[开发复盘与实机短片](https://zhuanlan.zhihu.com/p/2116939721708523855)看修改后的翻牌时机。

## 使用边界

在独立测试项目中操作。写入、保存和对外发布是不同操作。需要持久化时明确要求保存并重开验证。不要公开授权信息、本机配置或私有项目数据。模型服务按所用工具的账号和套餐执行。
