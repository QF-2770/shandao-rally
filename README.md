# 山道拉力 · Shandao Rally

无尽雨天山道拉力 —— 单文件 WebGL2 网页赛车游戏。本仓库开源 **单机版 v1.9.2** 完整源码，可直接用支持 WebGL2 的现代浏览器离线运行。

![山道拉力 实机画面](screenshots/gameplay.jpg)

![车库与车漆](screenshots/garage.jpg)

## 玩法特色

- 雨天山道竞速：手刹漂移、氮气回充、坡度与急弯、多主题天气与时段。
- 9 辆可选车辆与车漆、合成音效、三语界面。
- 自由探索 / 计时挑战 / 每日挑战、幽灵车与本地排行榜。
- 自绘地图工坊：手绘路线与坡度曲线，生成可跑赛道。
- 成就、称号、车手名与涂鸦签名。
- 桌面键盘与手机触控双端操作，手机默认低画质并支持画质持久化。

## 直接运行

下载仓库后双击 `index.html` 即可（无需本地服务器）。也可以用 GitHub Pages 直接托管本仓库，入口为根目录 `index.html`。

建议横屏游玩；如果浏览器不支持 WebGL2，请换用新版 Chrome / Edge / Firefox / Safari。

### 操作

- 键盘：`W/A/S/D` 或方向键驾驶，`Shift` / `Space` 漂移与氮气，`V` 切换视角，`Esc` 设置；具体以游戏内新手教程为准。
- 手机：左下转向、右下油门/刹车/漂移/氮气，可调触控布局与灵敏度。

## 版本与分支

- 当前开源版本：**v1.9.2（单机版 / 海外 H5 单机版）**。
- 本仓库**只包含单机版 H5 源码**：无联机、无房间、无 WebSocket/MQTT、无广告 SDK、无登录、无支付、无数据上报。
- 联机版、服务端代码、平台后台配置、广告配置、安卓签名工程等**不在本仓库内**。

## 技术与结构

```text
index.html        完整单文件游戏（HTML + CSS + JS，可读源码）
LICENSE           AGPL-3.0 许可全文
NOTICE.md         上游归属与修改说明
screenshots/      README 展示截图（实机素材）
```

- 渲染：WebGL2，单文件无外部依赖。
- 存档：浏览器本地存储（localStorage / IndexedDB）。
- 打开 `index.html` 即可运行；发布到网页时请同时保留本仓库源码入口以满足 AGPL 第 13 条。

## 授权与署名

本作是上游项目 **Hill Pass Trail** 的修改版（衍生作品），依据 **GNU Affero General Public License v3.0 或更高版本（AGPL-3.0-or-later）** 发布。

- 上游项目：https://github.com/Threebooks/hill-pass-trail
- 原始版权：Copyright (c) 2026 Hill Pass Trail Contributors
- 修改部分版权：Copyright (c) 2026 山道拉力贡献者
- 制作 / 署名：祈风
- 许可全文：见 `LICENSE`；更多说明见 `NOTICE.md`

如果你把本游戏或其修改版部署为网络服务供人在线游玩，请按 AGPL 第 13 条向用户提供对应完整源码（例如保留本仓库链接或源码入口）。

## 截图说明

README 中的截图来自游戏实机截图/录屏合成素材，仅用于展示本作画面。