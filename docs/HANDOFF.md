# MecchaCamouflage 交接文档

2026-11-28 更新。录制回放修复基于 `airesein/main` 的 `6c8b373`，工作分支为 `codex/recorded-stroke-coverage`。

## 仓库与构建

| 仓库 | 用途 |
| --- | --- |
| [acentrist/MecchaCamouflage](https://github.com/acentrist/MecchaCamouflage) | 原始上游 |
| [airesein/MecchaCamouflage](https://github.com/airesein/MecchaCamouflage) | 录制功能及本次修复的直接基线 |
| [2786612619gj-svg/MecchaCamouflage](https://github.com/2786612619gj-svg/MecchaCamouflage/actions) | 当前 fork 的 Windows CI 和构建包 |

此前可选绘画方案的 Windows CI 已通过。[方案版本 CI](https://github.com/2786612619gj-svg/MecchaCamouflage/actions/runs/46112673474)

Windows 构建需要 x64 MSVC、PowerShell、.NET 10 SDK 和 `third_party/minhook`。在仓库根目录运行：

```powershell
git submodule update --init --recursive third_party/minhook
.\scripts\build.ps1 -ShowTimings
dotnet run --project src/csharp/MecchaCamouflage.Tests/MecchaCamouflage.Tests.csproj -c Release
```

开发构建产物在 `.build/bin/`。CI 的打包校验完成后，Actions 运行页会提供 `meccacamouflage` 产物。

## 当前功能

- Reuse Paint 支持六种体型。回放和录制使用同一体型及 UV 布局。
- `.mcpaint` 保存 `manifest.json`、原始 albedo/PBR RGBA 及对应 PNG。有录制时也保存 `strokes.json`。导出目录位于 `%LOCALAPPDATA%\MecchaCamouflage\versions\<version>\paint-exports`。
- 纹理回放保留原始颜色和材质值，笔刷可按局部细节变化。自适应、轮廓铺色、主色打底仍是原生纹理规划器的方案。录制版 UI 的 Reuse Paint 使用 Record、Stop Recording、Export Paint、Start 和 Preview 的工作流。
- 使用 **Record → 游戏内绘画 → Stop Recording → Export Paint** 保存原始笔触。**Preview** 读取归档的完整纹理并保留本地快照。无笔触的旧归档仍可用 Preview 查看。
- **Start** 先按顺序重放归档笔触。UV 缺失或越界时，会尝试用已验证网格与三角锚点还原。若有活动 Preview，先恢复快照，避免本地预览掩盖漏涂。

## 重放范围

Start 只提交 `strokes.json` 中可以定位的原始笔划。归档中有 86 笔且都能定位时，实际提交 86 笔。应用日志报告提交数量、从三角锚点还原的笔划数及跳过的笔划数。

Preview 显示完整归档纹理。录制前已有的涂装和录制期间未捕获到的区域可能只在 Preview 里出现。

## 代码与验证入口

| 入口 | 职责 |
| --- | --- |
| [HostSession.cs](../src/csharp/MecchaCamouflage.Controller/HostSession.cs) | 准备归档并发起录制笔划回放 |
| [bridge.cpp](../src/native/bridge/bridge.cpp) | 解析笔触、还原 Preview、纹理读回和游戏队列 |
| [paint_stroke_recording.hpp](../src/native/include/paint_stroke_recording.hpp) | 笔触 JSON 和几何字段 |
| [paint_texture_replay.hpp](../src/native/include/paint_texture_replay.hpp) | 原始纹理采样、覆盖范围比较与补笔规划 |
| [transform_validation_test.cpp](../src/native/tests/transform_validation_test.cpp) | 录制几何、材质差异和补笔掩码回归 |
| [paint-stroke-recording.md](paint-stroke-recording.md) | 录制路由、归档兼容和诊断 |
| [runtime-paint-replication-validation.md](runtime-paint-replication-validation.md) | 联机验证步骤 |

Windows 游戏内验证应使用同一份归档和同一体型，核对 Start 实际提交的笔划数，并对照 Preview、Start 后本机画面及另一名玩家看到的结果。
