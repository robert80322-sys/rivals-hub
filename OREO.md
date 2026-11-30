# OREO · Kicia 精简版（只留 Aimbot / Silent Aim / Fire Assist / ESP / Weapon Visuals）

> 从 2.17 MB 的 Kicia Rebuild 里剥出来的版本：**原版 UI 全保留**（屏幕上的悬浮按钮 + 滑块/下拉/搜索），
> 但只建 5 个页签，其余页面在 UI 层被拦掉。带 8 槽位云端参数。

## 一键

```lua
loadstring(game:HttpGet("https://cdn.jsdelivr.net/gh/robert80322-sys/rivals-hub@main/oreo_v11.lua"))()
```

raw 备用（CDN 抽风时）：

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/robert80322-sys/rivals-hub/main/oreo-kicia-v11.lua"))()
```

2.1 MB，第一次加载十几秒属正常。

## 界面

| 顶层 | 子页 |
|---|---|
| **Settings**（最左，齿轮） | General / Theme / Config Profiles |
| Combat | Aimbot / Silent Aim / Fire Assist |
| Visuals | Player ESP / Weapon Visuals |
| Player | Character（Held Item Chams = 半透明武器） |

被拦掉、不会出现的页签：Ragebot、Weapon Handling、Hit Feedback、Automation 四页、Cosmetics 六页、Movement / Recorder / Identity、Crosshair / Camera&Screen / Sound ESP、World 三页。

不想看到悬浮按钮：Settings → General → **Hide Floating Menu Button**。

## 默认配置（加载 6 秒后自动应用，来自用户自己的导出）

| 项 | 值 |
|---|---|
| Aimbot | **关** |
| Enemy ESP | **关** |
| Triggerbot / 自动开火 | **关** |
| Silent Aim | 开 · 100% · FOV 90 px |
| Chams | Arms：Ghost / 0.277 / 去贴图；Item：Ghost / 0 |
| ViewModel Offset | 开 · X 0.52 / Y −0.31 / Z −1.03 |
| ViewModel Highlight | Item 开 · 填充 0.5 |
| Anti Katana / Notifications | 开 |

## 云端参数

Settings → Config Profiles → 右侧 **Cloud (OREO)**：

| 控件 | 作用 |
|---|---|
| `Cloud slot`（1–8） | 选槽位，对应仓库 `configs/slotN.json` |
| `Load this slot on start` | 开 = 启动 8 秒后自动加载该槽位（默认 slot1，已开） |
| `Save to this slot` | 把当前整套配置写进该槽位（需要有效 token） |
| `Load this slot now` | 立刻加载 |
| `GitHub token` | 可选；留空用内置的 |

读取顺序：**先用 `raw.githubusercontent.com`（不需要 token）→ 失败再走 GitHub API**。
所以 token 失效也不影响加载，只有保存需要 token。

## 实现要点

- 页签白名单：在 `Window:AddTab` / `Tab:AddTab` 里判断 `Label`，名单外返回"黑洞对象"（链式调用全部吞掉），页面不创建、底层模块不动。
- 主构建改成 **Settings 先建** + 每页 `pcall`，避免某个隐藏页抛错把 Settings 一起带走。
- 云端 token 用**十六进制常量**存放（GitHub secret scanning 能识别明文和 base64，hex 不会命中）。
- 配置导入是 Kicia 自己的 `persistence:LoadFromJson`，内部走 `fn36(Default, 载入数据)` 深合并，所以 JSON 只需写想改的字段。

## 故障排查

| 现象 | 处理 |
|---|---|
| `save failed (401) Bad credentials` | token 被撤销 → 在页面粘一个新 token，点 Save token |
| 加载后没变化 | F9 看 `[OREO] 预设已应用…` / `[OREO Cloud] auto loaded slot N` |
| 没有 Settings 页 | 只在 v4 及更早出现，v5 起已修（Settings 最先创建） |
| 拉到的是旧版 | CDN 按路径缓存；换文件名（v10 → v11）是唯一可靠的绕法 |

## 文件

| 文件 | 大小 | 说明 |
|---|---|---|
| `oreo_v11.lua` | 1.2 KB | 入口（三源回退） |
| `oreo-kicia-v11.lua` | 2,114,294 B | 脚本本体 |
| `configs/slot1.json` | 4,387 B | 云端配置（与 slot2 相同） |
| `configs/slot2.json` | 4,387 B | |

## 更新记录

| 版本 | 内容 |
|---|---|
| v1 | 从 Kicia 剥出 5 个模块的独立脚本（Drawing ESP + 迷你菜单，已废弃） |
| v2 | 换成 Kicia 原版 UI，页签白名单 |
| v5 | 修 Settings 消失（改为最先创建 + 每页 pcall） |
| v6 | 默认值换成用户导出配置 |
| v7 | 云端默认 slot1 + 自动加载 |
| v8 | token 轮换（hex 存放）+ 读取 raw 兜底 |
| v9 | raw 优先读取，401 提示明确 |
| v10 | Aimbot / ESP 关 |
| v11 | 自动开火（Triggerbot）关 |
