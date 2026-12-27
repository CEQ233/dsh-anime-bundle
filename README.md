# dsh-anime-bundle · 二次元大肥鱼模式

> **第三方插件，非 DeepSeek / DSH 官方出品。**
> 与「大肥鱼」人设、`dafy-whale-theme`、`dsh-boot-suite` 的作者（LeeRolling / 沈宏宏）**没有隶属、授权或合作关系**。
> 本插件只是把你**自己**装的这套二次元外观插件编排成一个开关；默认清单里每个插件的版权归各自作者所有，
> 本包**不打包**它们的任何代码、素材或字体。

一个设置页，把「这一套二次元外观」当成一个整体来管：总开关、人格开关、插件清单、一键装回缺失、检查更新。

- **模式总开关**：一键关掉 / 恢复整套二次元外观。关闭时记住当前组合，再开启按这份组合恢复；想换基准点「记住当前组合」。
- **肥鱼娘人格**：打开后把人格段落注入系统提示词，关闭立刻回到正常模式；下一条消息生效，不用重启。设置页有自检，会读一遍组装后的提示词确认段落进去了。
- **插件清单**：默认 10 个，可单独开关；显示版本、未安装、本地链接、可更新。
- **添加 / 移除插件**：「添加插件」列出**已安装但不在清单里**的第三方插件，可加入外观或功能组；每行的 `×` 只把条目从清单移除，**不卸载、不改开关**；「恢复默认清单」一键还原。
- **一键下载缺失**：按清单里的锁定版本把缺的插件装回来，并把原本开着的重新打开。
- **检查更新 / 更新全部**：走 npm 仓库比对**兼容当前 DSH 的**最新版；DSH 0.3 用官方 `updateBundle`（先校验兼容性，失败自动回滚），老宿主回退到「先卸载、再安装」。
- **插件本体更新**：设置页底部显示本插件当前版本，一键比对 npm 上的 `latest`，附 GitHub / npm 链接；主「检查更新」也会顺带查一次本体。不会在运行中替换自身，更新走「设置 → 插件」卸载后重装。
- **自检**：提示词、状态文件、插件清单各查一遍，结果直接显示在页面上。

版本变更见 [CHANGELOG.md](CHANGELOG.md)。

## 安装

```bash
# 普通 DSH
dsh plugin --profile <profile> add dsh-anime-bundle
```

桌面端：**设置 → 插件 → 添加插件**，输入 `dsh-anime-bundle`。

本地开发（指向克隆目录）：

```bash
dsh plugin --profile desktop add "link:<克隆下来的目录>"
```

装完刷新页面；Host 侧改代码要在「设置 → 插件」里把这个插件关一次再开（或重启 DSH），Client 侧改代码刷新页面即可。

## 入口

设置 → **大肥鱼模式**（与「启动动画」「聊天背景」同一列）。

## 默认清单

| 插件 | 分组 | 锁定版本 |
|---|---|---|
| `dafy-whale-theme` 蓝色大肥鱼主题 | 外观 | 2.5.2 |
| `dsh-whale-widget` 鲸鱼挂件 | 外观 | 0.4.3 |
| `dsh-boot-suite` 开机动画套件 | 外观 | 2.16.21 |
| `dsh-splash-animation` 开屏动画 | 外观 | GitHub（默认关闭） |
| `@smalltailqwq/dsh-client-ui-skin-deep-whale-manager` 皮肤管理器 | 外观 | 0.4.0-rc.1 |
| `@smalltailqwq/dsh-client-ui-skin-maid-atelier` 深海女仆工坊 | 外观 | 0.4.0-rc.1 |
| `dsh-mnemon` 记忆 | 功能 | 1.0.7 |
| `dsh-context` 上下文面板 | 功能 | 0.100.1 |
| `dsh-media-serve` 媒体服务 | 功能 | 0.2.4 |
| `dsh-mcp-panel` MCP 面板 | 功能 | 0.7.10 |

这些**都不随本插件打包**，安装时按清单单独拉取：npm 包用锁定版本，`dsh-splash-animation` 走 GitHub 仓库。
`dsh-splash-animation` 和「开机动画套件」的开场动画建议**二选一**，默认关闭，需要时在「大肥鱼模式」里单独打开。
它不参与 npm 更新检查（不在 npm 上）；更新时重新从 GitHub 安装即可。

本版本要求 **DSH 0.4.0-rc.1** 或更高的 0.4.x。0.3 起 WebServer 路由默认要求认证，
设置页的同源请求会自动带 Cookie；更新全部只选择兼容当前 DSH 的版本。

> `dsh-mnemon` 上游 npm 1.0.7 的 `engines.dsh` 还没写 `0.4.0-rc.1`（上游 main 已补上，
> 但 npm 还没发新版）。本机用的是加上同样引擎声明的本地 1.0.7 副本；等上游发布带修复的版本后，
> 再把清单 pin 换成那个 npm 版本即可。

## 增删规则

- 只列 `installed: true` 的第三方 bundle；`@deepseek-ai/*` 和官方插件不在这里管，请去「设置 → 插件」。
- 加入时把当前版本记成 `pin`（npm）或本地路径（link），「一键下载缺失」按这个版本装回来。
- 移除只是从清单里拿掉，**不卸载、不改开关**；想彻底卸载请用「设置 → 插件」。
- 移除默认条目后再加回来，会恢复它原本的分组（外观 / 功能）。

## 状态

`` `~/.dsh/dafy-mode.json` `` —— 人格开关、模式开关、记住的组合、更新检查结果、运行期增删的 `added` / `removed`。

> 文件名的 `dafy-mode` 是历史遗留标识（与内部路由 `/dafy-mode/*` 一起保留），为了从早期版本升级时不丢设置。
> 包名、设置页显示名与它的含义无关。

## 本体更新

设置页底部「插件本体」显示的是**当前正在运行的** `package.json` 版本；点「检查本体更新」会去 npm 取
`dsh-anime-bundle@latest` 比对。有新版本时给出版本号、GitHub 与 npm 链接。

本插件不会在运行中把自己卸载重装（那会先把提供这个页面的插件卸载掉）。更新请走官方路径：
**设置 → 插件 → 卸载 `dsh-anime-bundle` → 重新添加**，或命令行：

```bash
dsh plugin --profile <profile> remove dsh-anime-bundle
dsh plugin --profile <profile> add dsh-anime-bundle@latest
```

上面的主「检查更新」也会顺带查一次本体，结果里会出现一条 `dsh-anime-bundle（本体）`。

## 它做了什么（安全说明）

- 所有开关都走 DSH 官方的插件管理路径（`pluginManager.setBundleEnabled`），和「设置 → 插件」按钮等价。
- 「一键下载缺失 / 更新全部」会让宿主用 pnpm 从 `registry.npmjs.org`（或你配置的镜像）安装清单里的包，
  安装内容完全由清单决定；不会执行清单以外的下载。
- Host 侧只读写 `~/.dsh/dafy-mode.json`；只有你点「检查更新 / 检查本体更新」时才会访问 npm registry（`registry.npmjs.org` 或你配置的镜像），不收集任何数据。

## 开发

| 想改什么 | 改哪里 |
|---|---|
| 人格口癖、称呼、开场白 | `persona.js` 的 `PERSONA_TEXT` |
| 默认清单、锁定版本、默认开关 | `catalog.js` 的 `MANAGED` |
| 运行期加 / 减插件 | 设置页「添加插件」/ 每行的 `×` / 「恢复默认清单」 |
| 页面文案（中 / 英） | `client.js` 顶部的 `zh` / `en` |
| 设置页名称、图标、描述 | `locale/zh.json`、`locale/en.json`、`icon.svg` |

## 许可与致谢

MIT（只覆盖本插件自己的代码与文案）。

默认清单里的插件由其各自作者发布并按各自许可分发；「大肥鱼 / 肥鱼娘」相关设定与素材的所有权归原作者。
本插件不包含、也不再分发这些素材。

---

## English

A settings page that treats your anime skin stack as one switch: toggle the whole look, flip a
persona prompt on/off, see every managed plugin's version, reinstall what's missing, and check for
updates — all through DSH's own plugin-manager APIs. The page also shows its own version and checks
npm for a newer `dsh-anime-bundle`; it never replaces itself while running, so update it from
**Settings → Plugins** (remove, then reinstall).

**Unofficial.** Not affiliated with or endorsed by DeepSeek, DSH, or the authors of the plugins in
the default list (`dafy-whale-theme`, `dsh-boot-suite`, the whale skins). Those packages keep their
own licenses and are installed separately from npm — none of their code or assets are bundled here.

```bash
dsh plugin --profile <profile> add dsh-anime-bundle
```

Then open **Settings → 大肥鱼模式**.
