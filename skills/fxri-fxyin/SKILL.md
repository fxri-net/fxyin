---
name: fxri-fxyin
description: 风音框架（fxri/fxyin）的接入与日常使用：安装与内核装配、配置叠加、响应信封与分页、常用 API、IDE 元数据与命令行入口。只要本次要把风音框架接入项目或日常使用它——首次装包并装配内核、组织配置目录与叠加规则、统一响应信封与分页、查某个类的方法签名、生成 IDE 元数据、安装技能入口薄壳，就加载；用户没点名也算。进入后按首屏分诊取用，没有对应条款直接退出，不必读完。唯一不覆盖：1.x 升级 2.x 的迁移（由 fxri-fxyin-upgrade 承接）。
license: Apache-2.0
metadata:
  version: "1.1.6"
  tier: optional
  triggers: [fxyin, 风音框架, KernelBuilder, 配置叠加, Envelope, MetaGenerator, fxyin 命令]
  author: fxri
  source: https://github.com/fxri-net/fxyin
---

# 风音框架接入与使用

> 本技能版本 1.1.6（随 fxri/fxyin 同批分发）。
>
> 本技能随 `fxri/fxyin` 仓库分发，只承载框架通用能力。业务项目的取舍（目录规划、门面去留、响应协议变更）属于项目自身决策，以项目任务记录为准，不写进本技能。

本技能是风音框架 2.x 接入与日常使用的入口：先用「何时使用」判断相关性，再按「分诊」表定位篇目。

## 何时使用

- 第一次接入框架：装包、装配内核、写入口、接命令行。
- 需要统一响应结构：五键信封、分页壳、格式化器、调试字段。
- 配置目录怎么组织、多目录如何叠加、点号路径怎么取值。
- 想让按字符串名称取对象的工厂方法在编辑器里补全出具体类。
- 只想快速查某个类有哪些方法、参数怎么写。

## 分诊

| 你在做什么 | 读哪篇 |
| --- | --- |
| 安装框架、装配内核、写入口与命令行、绑定宿主容器 | `references/setup.md` |
| 统一响应：信封五键、分页四键、格式化与调试 | `references/response.md` |
| 配置目录、递归加载、覆盖规则、纯数组约束 | `references/config.md` |
| 编辑器补全、`.phpstorm.meta.php` 生成与校验 | `references/ide.md` |
| 命令行入口：技能薄壳、升级体检、代码扫描 | `references/cli.md` |
| 只查某个类的方法签名与返回值 | `references/api.md` |

分诊表没有对应行时直接退出，不必读完；本技能不接管的范围见文末「边界声明」。

需要完整参数表、注意事项与示例时，优先读包内 `references/` 对应篇目。源码仓库另有更完整的 `docs/` 页面：接入看 `docs/getting-started.md` 与 `docs/kernel.md`，其余按能力页 `docs/param.md`、`docs/data.md`、`docs/text.md`、`docs/file.md`、`docs/http.md`、`docs/config.md`、`docs/ide.md`、`docs/cli.md`；`docs/` 不随包分发，安装后读包内 `references/` 即可。

## 常用命令

最短路径是先 `composer require fxri/fxyin`，再在接入项目用 `php vendor/bin/fxyin help` 查看全部命令；安装细节与宿主容器绑定见 `references/setup.md`，`skills`、`upgrade`、`scan` 等命令示例见 `references/cli.md`。

元数据生成器是 `Fxri\Tooling\MetaGenerator`，提供 `render(array $registries)` 与 `check(string $file, array $registries)`；写盘、composer 脚本与 CI 校验方式见 `references/ide.md`。

## 边界声明

- 不接管路由、依赖注入容器、中间件与 MVC 基类；装配结果只读，运行期改配置只进 `configStore()` 覆盖层。
- 参数层只做定形与取值，不做业务校验与标量强转；校验失败自行抛 `Fxri\Exception\ValidationException`。
- 视图只解析模板路径并做越界校验，模板引擎由接入方实现。
- IDE 元数据只有 PhpStorm 与 Intelephense 读取，其它 IDE 仍回退到工厂方法声明的返回类型（一般是 `object`），运行行为不受影响。
- 1.x 升级 2.x 的体检、路线、基线不在此技能，见 `fxri-fxyin-upgrade`。
- 本技能不含任何业务项目的目录约定、门面保留策略或对外协议决策。
