---
name: fxri-fxyin-upgrade
description: 风音框架（fxri/fxyin）1.x 升级 2.x 的迁移指引：体检画像、旧 API 统计、只减不增基线、S、M、L 路线、八阶段验收与回滚、旧新写法映射。只要本次要把风音框架从 1.x 升到 2.x——评估改动量与路线、按阶段推进并设置门禁、改写旧调用、为多人并行迁移设基线，就加载；用户没点名也算。进入后按首屏分诊取用，没有对应条款直接退出，不必读完。唯一不覆盖：升级完成后的日常接入与 API 使用（由 fxri-fxyin 承接）。
license: Apache-2.0
metadata:
  version: "1.0.5"
  tier: optional
  triggers: [1.x 升级 2.x, 迁移 fxyin, 门面移除, extend/fxri/base, 对等矩阵, 基线]
  author: fxri
  source: https://github.com/fxri-net/fxyin
---

# 风音框架（fxri/fxyin）1.x 升级 2.x

> 本技能版本 1.0.5（随 fxri/fxyin 同批分发）。
>
> 本技能只承载框架通用的迁移步骤与对照关系。升级后的响应结构、配置加载写法统一指回 `fxri-fxyin` 技能中的 `response.md` 与 `config.md`，此处不重复；未安装该技能时，读 `toolkit skill status` 打印的技能源目录下同名文件。业务项目的迁移优先级、过渡层去留、对外协议变更排期属于项目自身决策，以项目任务记录为准。

本技能是风音框架 1.x 升级 2.x 的入口：先用「何时使用」判断相关性，再按「分诊」表定位篇目。

## 何时使用

- 项目仍在 1.x，要评估改动量与路线。
- 已经决定升级，需要按阶段推进并设置门禁。
- 看到旧写法（门面、全局函数、点分模式号、六元响应数组），要查对应新写法。
- 需要为多人并行迁移设置「只减不增」的基线。

## 分诊

| 你在做什么 | 读哪篇 |
| --- | --- |
| 还没体检、不知道体量 | `references/inspect.md`（`profile`、`scan`、`baseline`） |
| 已知体量，要选路线与排阶段 | `references/stages.md`（S、M、L 路线与阶段 0–7） |
| 手上有旧调用要改写 | `references/mapping.md`（门面与分域映射） |
| 问响应信封怎么组、分页壳 | `fxri-fxyin` 技能中的 `response.md` |
| 问配置目录怎么拆、怎么叠加 | `fxri-fxyin` 技能中的 `config.md` |

分诊表没有对应行时直接退出，不必读完；不接管的范围见文末「边界声明」。跨技能篇目未安装时，读 `toolkit skill status` 打印的技能源目录下同名文件。

判断依据与逐条说明以包内 references 为准：体检与基线见 `references/inspect.md`，路线与阶段见 `references/stages.md`，旧新对照见 `references/mapping.md`。源码仓库另有更完整的 `docs/upgrade/index.md` 总览、`docs/upgrade/checklist.md` 清单、`docs/upgrade/api.md` 的 API 对照、`docs/upgrade/parity.md` 对等矩阵、`docs/upgrade/runtime.md` 接入形态、`docs/upgrade/extend.md` 扩展目录；`docs/` 不随包分发，安装后读包内 references 即可。

## 常用命令

体检工具随包分发：接入项目装好 `fxri/fxyin` 后用 `php vendor/bin/fxyin upgrade`；尚未接入的项目检出框架仓库，用 `php fxyin upgrade`，对目标项目只读运行。

```bash
# 项目画像：PHP、宿主框架、入口、扩展模块、调用量档位与阻塞项
php vendor/bin/fxyin upgrade profile --root=<项目> --markdown

# 旧 API 统计：按目录与能力域给出替换建议
php vendor/bin/fxyin upgrade scan --root=<项目> --markdown

# 生成只减不增的基线
php vendor/bin/fxyin upgrade baseline --root=<项目> --write --baseline=<文件>

# 校验基线：任一目录高于基线即失败，可直接用于流水线门禁
php vendor/bin/fxyin upgrade baseline --root=<项目> --check --baseline=<文件>
```

## 边界声明

- 不负责 PHP 版本升级本身；实际运行版本低于 8.2 时先完成 PHP 升级，再回到迁移。
- 不代替 Composer 接入：没有 `composer.json` 的项目先补接入，本技能只给出路线。
- 不把独立扩展模块计入迁移范围；哪些模块属于本次范围由项目判断。
- 体检工具只读，不 `include` 项目文件、不执行 Composer；它给出线索，不替项目做决策。
- 不重复响应与配置细节：五键信封、分页壳、配置递归与覆盖规则见 `fxri-fxyin` 技能中的 `response.md` 与 `config.md`；未安装该技能时，读 `toolkit skill status` 打印的技能源目录下同名文件。
- 迁移完成后的删除动作与旧目录清理须由项目确认后再执行，技能不提供自动删除命令。
