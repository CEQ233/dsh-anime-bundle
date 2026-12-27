# 更新日志

## 1.0.7 — 2026-12-27

### 适配

- **支持 DSH 0.4.0-rc.1**：`engines.dsh` 改为 `^0.4.0-rc.1`，peer 范围同步改为 `>=0.4.0-rc.1 <0.5.0-0`。
- 对照 0.3.0-rc.1 → 0.4.0-rc.1 的升级指南，未发现影响本插件所用
  WebServer / PluginManager / SystemPrompt / 设置插槽的破坏性变更；继续使用
  `listVersions` + `updateBundle`，实测在 0.4 上更新 5 个插件成功。
- `dsh-mnemon` 上游 npm 1.0.7 尚未带上 `0.4.0-rc.1` 的 engines 声明（上游 main 已补上）；
  本机使用加上同一引擎声明的本地 1.0.7 副本。

### 变更

- 默认清单 pin 刷新到当前最新兼容版本：
  `dsh-whale-widget` 0.4.2 → **0.4.3**、`dsh-boot-suite` 2.16.18 → **2.16.21**、
  `deep-whale-manager` / `maid-atelier` 0.3.0-rc.1 → **0.4.0-rc.1**、
  `dsh-mnemon` 0.5.67 → **1.0.7**、`dsh-context` 0.94.1 → **0.100.1**、
  `dsh-mcp-panel` 0.6.37 → **0.7.10**。
  `dafy-whale-theme` 2.5.2、`dsh-media-serve` 0.2.4 已是最新。

## 1.0.6 — 2026-12-13

### 适配

- **支持 DSH 0.3.0-rc.1**：`engines.dsh` 改为 `^0.3.0-rc.1`，peer 范围同步改为 `>=0.3.0-rc.1 <0.4.0-0`。
  0.3 起 WebServer 路由默认要求认证；设置页同源请求会自动带 Cookie，无需额外改动。
- 更新检查改用 `pluginManager.listVersions()`，只把**兼容当前 DSH** 的版本算作可更新；
  `更新全部` 改用 0.3 的 `pluginManager.updateBundle()`（先校验、失败自动回滚），
  没有该 API 时回退到旧的「卸载再安装」路径。
- 只把与当前 DSH 兼容的版本算作可更新目标，不兼容的版本会被跳过。

### 变更

- 默认清单 pin 刷新到当前最新兼容版本：
  `dafy-whale-theme` 2.1.0 → **2.5.2**、`dsh-boot-suite` 2.16.13 → **2.16.18**、
  `deep-whale-manager` 0.1.11 → **0.3.0-rc.1**、`maid-atelier` 0.1.12 → **0.3.0-rc.1**、
  `dsh-mnemon` 0.5.53 → **0.5.67**、`dsh-context` 0.87.1 → **0.94.1**、
  `dsh-mcp-panel` 0.6.35 → **0.6.37**。
  `dsh-whale-widget` 0.4.2、`dsh-media-serve` 0.2.4 已是最新。

## 1.0.5 — 2026-11-23

### 新增

- 默认清单加入 **`dsh-context`（上下文面板）**，归入「功能」组、默认开启。

### 变更

- 所有 npm 条目的锁定版本刷新到当前最新：
  `dsh-boot-suite` 2.16.5 → **2.16.13**、`deep-whale-manager` 0.1.8 → **0.1.11**、
  `maid-atelier` 0.1.9 → **0.1.12**、`dsh-mnemon` 0.5.39 → **0.5.53**、
  `dsh-mcp-panel` 0.6.29 → **0.6.35**，新增 `dsh-context` **0.87.1**。
  （`dafy-whale-theme` 2.1.0、`dsh-whale-widget` 0.4.2、`dsh-media-serve` 0.2.4 已是最新。）
- 清单由 9 项增至 10 项，README 表格同步。

## 1.0.4 — 2026-11-05

### 新增

- **清单支持 GitHub 来源**：`catalog.js` 新增 `kind: 'github'`，「一键下载缺失」会把
  `github:owner/repo` 原样交给宿主安装。
- **新增「开屏动画」**：`dsh-splash-animation`（`github:KDDKBD/DeepSeek-splash-animation`），
  归入外观组、**默认关闭**，与「开机动画套件」的开场动画二选一。
- 设置页对 GitHub 来源的插件显示 `GitHub` 徽章。

### 变更

- `dsh-boot-suite` 的锁定版本 **2.16.2 → 2.16.5**，避免「一键下载缺失」把已升级的用户装回旧版。
- README 清单表由 8 项更新为 9 项，补充 GitHub 来源的安装与二选一说明。
