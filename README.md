# MoviePilot-Plugins（社区冻结版）

本仓库提供 **网盘订阅助手 Plus**（插件 ID：`CloudSubscribePlus`），是
[odomu/MoviePilot-Plugins](https://github.com/odomu/MoviePilot-Plugins) 中
**网盘订阅助手（CloudSubscribe）** 的社区修补分支。

- 原作者：**odomu**　上游仓库：<https://github.com/odomu/MoviePilot-Plugins>
- 基于上游 `1.7.13`（main @ `d0189698`）源码
- 版本**冻结**在 `1.7.15`，不跟随上游更新

## 为什么有这个仓库

上游 1.7.13 存在三个在实际使用中会造成困扰的问题。本仓库在**不改变任何功能**的前提下只做最小修补。

### 1. CF 质询误判

`utils/cloudflare.py` 的 `_CHALLENGE_MARKERS` 把 `cdn-cgi/challenge-platform` 当作强特征。Cloudflare 的 JS Detections 会把该脚本注入**所有页面（含正常页面）**，于是正常返回的搜索结果页被判成质询页，白跑一轮浏览器兜底。

修补：降为弱特征，必须配合 `403/503` 才算质询。

实测：正常搜索结果页 25113 字节只命中该项弱特征，真实质询页 5462 字节命中 4 项。

### 2. seedhub 未接入外部求解服务

`search/seedhub/security.py` 直接调用本地 `playwright_snapshot()`，插件配置里的 `cf_solver_url` / `cf_solver_key` 对它不生效；同在有 CF 后面的 uindex 走的是 `fetch_cloudflare_html()` → 外部求解服务。

修补：seedhub 先试 `solve_via_external_solver()`，失败再回落本地浏览器，与 uindex 行为一致。

### 3. 依赖版本未设上限

`requirements.txt` 只写 `p115client>=0.0.9.6.5.1`。pip 会装到当前最新 **0.0.9.7.8.3**，而 0.0.9.7.3 起的版本在 MoviePilot 官方镜像里**全部**无法导入（`type.py` 与 `const.py` 循环 import），表现为「插件在、115 突然不可用」。同时 `python-concurrenttools` 0.1.9 把 `threadpool_map` 改名为 `thread_conmap`，与可用版本不兼容。

修补：`p115client>=0.0.9.6.5.1,<0.0.9.7`、`python-concurrenttools>=0.1.8,<0.1.9`。

### 4. 前端仍硬编码旧插件名（1.7.15 修复）

1.7.14 只改了后端 8 处标识，但已构建的 `dist/assets/*.js` 里仍有 **17 处** `CloudSubscribe` 字面量（`client.js` 的 `plugin/${id}/...` 路径拼接、各对话框的 `pluginId` 默认值、`__federation_expose_Page` 的数据源等）。结果是插件卡片打开后，页面仍向 `CloudSubscribe` 请求，而该插件已停用 → 所有接口 404，界面空白、右下角报 `not found`。

修补：`dist` 内全部更正为 `CloudSubscribePlus`，版本升至 `1.7.15`。

## 与上游的差异（完整清单）

| 项目 | 上游 CloudSubscribe | 本仓库 CloudSubscribePlus |
|---|---|---|
| 插件 ID / 目录 | `CloudSubscribe` / `cloudsubscribe` | `CloudSubscribePlus` / `cloudsubscribeplus` |
| 插件名 | 网盘订阅助手 | 网盘订阅助手 Plus |
| 配置前缀 | `cloudsubscribe_` | `cloudsubscribeplus_` |
| 数据目录 | `/config/plugins/CloudSubscribe` | `/config/plugins/CloudSubscribePlus` |
| 平台历史来源 | `cloudsubscribe://` | `cloudsubscribeplus://` |
| 后台服务 ID | `CloudSubscribe*` | `CloudSubscribePlus*` |
| 前端 CSS 全局键 | `css__cloudsubscribe__` | `css__cloudsubscribeplus__` |

改名是为了两个插件可以**并存**：装上新版后旧版可以继续跑或随时卸载，互不覆盖配置、历史与服务。

代价：新插件是全新身份，**115 授权、插件配置、转存历史不会自动继承**。首次使用需要在插件页重新扫码登录 115 并检查配置。

## 安装

在 MoviePilot 的 **设置 → 插件 → 插件仓库地址** 中加入：

```
https://github.com/jdldgood-dev/MoviePilot-Plugins
```

然后在插件市场搜索 **网盘订阅助手 Plus** 安装。

## 已知问题（未修补，属上游行为）

- `hdhaven.cc` / `dian115.com` 域名当前无法解析，插件内配置的是 `hdhaven.com` / `m.dian115.com`，源站状态需自行确认。
- 插件自带的「插件备份/恢复」是一次性的，且备份里的 cloudsubscribe 为未打补丁原版，依赖它恢复会覆盖修补内容。

## 许可

沿用上游 **GPL-3.0**，见 [LICENSE](LICENSE)。全部源码与修改一并开放。
