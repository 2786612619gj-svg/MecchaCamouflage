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

## 空白补笔

笔触列表只覆盖录制期间捕获的笔划。此前 Start 在游戏队列排空后完成，归档完整纹理里未被笔划覆盖的区域会留下空白。

修复后，队列排空时读取同一个绘画组件实际渲染的 albedo 和 PBR，与归档逐区域对比。补笔沿用游戏绘画队列，只为存在差异的笔刷覆盖范围生成。若所有录制笔划的几何均无法还原，仍可按归档纹理补画。已匹配区域会直接完成。应用日志分别报告原始笔划数和补笔数。

## 代码与验证入口

| 入口 | 职责 |
| --- | --- |
| [HostSession.cs](../src/csharp/MecchaCamouflage.Controller/HostSession.cs) | 准备归档、按顺序执行录制回放和补笔 |
| [bridge.cpp](../src/native/bridge/bridge.cpp) | 解析笔触、还原 Preview、纹理读回和游戏队列 |
| [paint_stroke_recording.hpp](../src/native/include/paint_stroke_recording.hpp) | 笔触 JSON 和几何字段 |
| [paint_texture_replay.hpp](../src/native/include/paint_texture_replay.hpp) | 原始纹理采样、覆盖范围比较与补笔规划 |
| [transform_validation_test.cpp](../src/native/tests/transform_validation_test.cpp) | 录制几何、材质差异和补笔掩码回归 |
| [paint-stroke-recording.md](paint-stroke-recording.md) | 录制路由、归档兼容和诊断 |
| [runtime-paint-replication-validation.md](runtime-paint-replication-validation.md) | 联机验证步骤 |

原生回归覆盖笔触中心之间残留的空白、只有材质不同的区域，以及已经匹配时的免补笔行为。Windows 游戏内验证应使用同一份归档和同一体型，对照 Preview、Start 后本机画面及另一名玩家看到的结果。补笔仍使用有限尺寸的笔刷，像素级一致性和实际耗时以游戏验证为准。
