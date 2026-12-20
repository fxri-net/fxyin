---
outline: [2, 2]
search: false
---

# 更新日志

> 完整变更历史以根 `CHANGELOG.md` 为准，本页由 toolkit 同步，勿手改（更新请运行 `toolkit release mirror`）。

历史版本：[1.x](./changelog/1.x)

## 2.2.17

> 2026-12-20 发布

本次发布：文档站主题刷新至 2.10，首页右侧卡片统一改名 heroCard 并修正双栏比例。

### ✨ 本次亮点

- 文档站主题：刷新至 2.10，去掉默认流程卡，公共外壳由主题提供，双栏宽度支持按令牌覆盖
- 首页卡片：右侧代码卡片改用 heroCard 命名，移除重复的外壳样式

## 2.2.16

> 2026-12-20 发布

本次发布：文档站主题刷新至 2.9，首页右侧新增代码卡片。

### ✨ 本次亮点

- 文档站主题：刷新至 2.9，取消 hero 标题与副标题宽度上限
- 首页卡片：右侧新增代码卡片，展示 KernelBuilder 装配片段与配置取值

## 2.2.15

> 2026-12-17 发布

本次发布：技能描述退出口径由正文分诊表统一承载，两个技能版本同步递增。

### ✨ 本次亮点

- 技能描述：fxri-fxyin 与 fxri-fxyin-upgrade 退出口径统一由正文分诊表承载，描述不再重复退出句
- 技能版本：两个技能版本号同步递增，随包可见

## 2.2.14

> 2026-12-15 发布

本次发布：修正运行时上报的版本常量，使包版本与代码内版本一致。

### ✨ 本次亮点

- 版本一致性：安装 2.2.13 后不再上报 2.2.12，运行时版本与包版本一致
- 发版入口：说明版本递增时自动回写版本常量与日志镜像，减少漏改

## 2.2.13

> 2026-12-15 发布

本次发布：技能文案对齐技能写作规范，文档导航把升级与迁移入口收敛到侧栏分组。

### ✨ 本次亮点

- 技能文案：描述边界统一为「不适用于：」列表式；跨技能引用补上未安装时的降级路径，源码仓 docs 指针改为包内 references 主入口。
- 文档导航：顶栏升级组收敛为升级总览入口，升级与迁移各页统一归侧栏分组。
- 首页索引：按侧栏顺序重排，压缩升级对照并补入接入与内核装配。

## 2.2.12

> 2026-12-13 发布

本次发布：技能入口改为分诊表，文档站升级主题并统一页面标题。

### ✨ 本次亮点

- 技能入口：`fxri-fxyin` 与 `fxri-fxyin-upgrade` 改为分诊表，补准入与退出条件，排除项收敛为一条
- 引用口径：技能与 references 的仓库文档引用以包内 reference 为主，跨技能引用写到文件名
- 文档站主题：升级至 2.7，新增宽窄切换、表格响应式、首屏宽度初始化与图表组件
- 页面标题：「内核与装配」改为「内核装配」，全站引用与导航同步
- 目录链接：修正 8 项目录表链接文案与目标页标题不一致
- 首页入口：特性卡补链接文案

## 2.2.11

> 2026-11-27 发布

本次发布：技能描述收敛为职责两句，薄壳标记升级为两段式并可自动校验。

### ✨ 本次亮点

- 技能描述：两个技能的 description 收敛为做什么 / 不做什么两句，触发词移入 frontmatter `triggers`，消费项目薄壳不再背负整段关键词
- 薄壳标记：改两段式 `v1.1`，旧 `v1` 按 `v1.0` 解析；重跑 `fxyin skills` 会把旧标记壳就地重写，不再当作项目自有文件跳过
- 薄壳校验：`fxyin skills --check` 扩展为「标记版本 + 正文逐字比对」，逐条报出缺壳、标记不一致与正文不一致并给出补齐命令
- 升级文档：修正 `fxri-fxyin-upgrade` 6 处指向不存在旧文件名链接，改到 `docs/upgrade/` 下的实际页面

## 2.2.10

> 2026-11-23 发布

本次发布：补充 composer 关键词，便于按 PHP 检索本包。

### ✨ 本次亮点

- 包元数据：补充 composer 关键词，与 package.json 元数据保持一致

## 2.2.9

> 2026-11-23 发布

本次发布：本仓 toolkit 用法升级到 v2，自带技能补齐元数据。

### ✨ 本次亮点

- 工程配置：本仓 toolkit 用法由 v1 等价替换为 v2，涉及 `task` / `skill` / `release`、`task.dir` 与忽略片段
- 技能元数据：自带技能补齐 `tier`，通过 `skill lint`

## 2.2.8

> 2026-11-23 发布

本次发布：响应扩展位改为具名映射，避免对象与数组翻转。

### ✨ 本次亮点

- 响应结构：`Envelope::toArray()` 的 `extend` / `debug` 统一为具名映射，空值输出 `{}`、列表归入保留键 `items`，不再出现对象 / 数组翻转与数字键
- 兼容性：`extend()` / `debug()` 仍返回数组，PHP 侧取值方式不变
- 文档：ADR-0001 页面标题统一为「v2 对 1.6.1 的能力对等架构」；`docs/http.md`、`docs/http-api.md` 与 `fxri-fxyin` 技能同步对象与 `items` 口径

## 2.2.7

> 2026-11-13 发布

本次发布：文档站导航与侧栏收敛为单一数据源。

### ✨ 本次亮点

- 文档站导航：导航与侧栏抽为 `docs/site-nav.json` 单一数据源，站点配置只做引用展开
- 站点校验：导航、主题与产物校验改由工具命令执行，移除三份本地校验脚本
- 站点配置：`docs/.vitepress/tsconfig.json` 开启 `resolveJsonModule`，支持配置导入 JSON

## 2.2.6

> 2026-11-06 发布

本次发布：发版自动回写框架版本常量。

### ✨ 本次亮点

- 版本同步：新增 `sync:version` 脚本，`changelog:version` 升版本后自动回写 `Package::VERSION`

## 2.2.5

> 2026-11-06 发布

本次发布：文档站新增 404 兜底与导航校验，升级文档按主题拆分。

### ✨ 本次亮点

- 404 页面：新增兜底页，加 `search: false` 并排除出站点地图，避免被搜索引擎当正常页收录
- 导航规范：新增导航校验，补搜索索引与站点地图两条断言并在构建后核验产物
- 升级文档：`migration-2.0.md` 拆为 API 对照与行为变更两页，升级页标题统一去掉「升级 2.0：」前缀
- 文档结构：升级相关页面迁入 `upgrade/`，顶栏收敛为 5 项、侧栏重排为 5 组，参考内容按域嵌套；升级文档按主题拆为四页，单页不再超过 300 行
- HTTP 文档：拆出 HTTP API 参考页，侧栏「升级」拆为「升级」与「迁移」两组，顶栏下拉补新页入口
- 依赖安全：门禁补 `composer audit` 依赖安全公告检查

## 2.2.4

> 2026-11-03 发布

本次发布：包元数据统一，工程脚本兼容未安装全局 toolkit 的环境。

### ✨ 本次亮点

- 包元数据：统一 author、repository、homepage、keywords 与字段顺序
- 工程脚本：toolkit 相关脚本改为显式探测全局命令，缺失时跳过

## 2.2.3

> 2026-11-03 发布

本次发布：文档站主题升级，更新日志镜像改由全局工具生成。

### ✨ 本次亮点

- 文档站主题：升到 2.1，改为中性底 + 单站强调色，渐变覆盖整页
- 顶部栏：统一为「FAQ → 更新日志」，答疑下拉中的常见问题提升为独立 FAQ 入口
- 更新日志镜像：改用全局 `toolkit changelog doc`，删除本地重复脚本
- 协作规则：`AGENTS.md` 补规则更新时间锚点与刷新纪律

## 2.2.2

> 2026-10-31 发布

本次发布：时间与下载接口改为失败即抛异常，命令行按安装域分发。

### ✨ 本次亮点

- 时间接口：`Text\Time::change()` 无法解析输入时抛 `InvalidArgumentException`，不再返回 `null`；`Time::relative()` 的 `now` 非整数时抛异常，不再静默回落到当前时间
- 翻译占位符：`Translation\ArrayTranslator` 与 `Translator::format()` 统一，支持 `{:name}` 与 `sprintf` 数字参数
- 下载接口：`Client::download()` 去掉响应体 UTF-8 BOM 与 `Curl` 对齐；响应缺少状态码或正文方法时抛 `RuntimeException`，不再按 200 放行
- 命令入口：`fxyin` 只分发当前安装可用的命令域，接入项目执行本仓专用命令时以「命令不可用」退出 2
- 缺陷修复：`Time::change()` 截断结果为 `0` 时不再误判失败；`Time::range()` 不再把逗号串空项当有效值，起止默认值生效
- 文档：技能薄壳注释改为指向 `php vendor/bin/fxyin skills`；`composer meta` 说明补「接入项目自行声明」限定，`fxri-fxyin` 同步并修正 `openssl` 为必需

## 2.2.1

> 2026-10-31 发布

本次发布：npm 包名统一为 @fxri/fxyin，变更集链路可正常消费。

### ✨ 本次亮点

- 包名：统一为 `@fxri/fxyin`，变更集链路可正常消费
- 文档：文档站更新日志补齐 2.2.0 版本块

## 2.2.0

> 2026-10-30 发布

本次发布：对外响应统一为五键结构，命令行入口与随包技能落地。

### 🚨 升级必读

- 响应结构：对外响应统一为 `code`、`message`、`data`、`extend`、`debug` 五键，`code` 为整数、默认 200；旧六元数组与 `isOk()` 别名不再保留，接入方按迁移文档改写响应读取
- 类名：`Security\LegacyCipher`、`Security\LegacyToken` 更名为 `DesCipher`、`DesToken`，引用处同步改名

### ✨ 本次亮点

- 命令行入口：统一为 `fxyin`，仓库内用 `php fxyin <命令>`，接入项目经 Composer bin 用 `php vendor/bin/fxyin <命令>`；`skills`、`upgrade`、`scan` 随包提供，`skills` 为原生实现
- AI 技能：随包提供 `fxri-fxyin` 与 `fxri-fxyin-upgrade` 两个技能及 `references/`，`SkillInstaller` 在项目面生成指向包内真源的入口薄壳，不复制正文
- IDE 元数据：`MetaGenerator` 渲染并校验 `.phpstorm.meta.php`，按字符串名称取对象的工厂方法可补全出具体类
- 配置与分页：`ConfigLoader` 支持递归扫描子目录与点号文件名；新增分页壳 `Data\Page`，分页列表统一放在 `data.records`
- 类型推导：`Envelope`、`Page`、`Formatter`、`Responder` 补 `@template` 泛型声明，编辑器可推导具体类型
- 升级体检：升级体检工具与对等矩阵快照随包分发，接入项目可直接运行 `vendor/bin/fxyin upgrade`
- 依赖兼容：`psr/log` 约束放宽为 `^1.1 || ^2.0 || ^3.0`，可与锁定 1.x 的宿主框架共存

## 2.1.2

> 2026-10-29 发布

本次发布：升级体检工具按项目配置解析，1.x 升级文档补齐。

### ✨ 本次亮点

- 升级体检：按项目配置解析应用目录、命名空间、扩展目录与全局函数，不再写死默认目录；识别框架副本内的本地新增方法，区分手写路由入口与风音 1.x 原生入口
- 升级文档：补充框架副本本地改动盘点、本地新增方法落点、ThinkPHP 8 接入与手写路由入口处理
- 发布标签：已发布版本标签重新指回对应提交，标签谱系与包仓库记录恢复一致，`git describe` 不再回落到 2.0.0

## 2.1.1

> 2026-10-28 发布

本次发布：行尾与编码门禁统一，移除 PHP 8.5 废弃调用。

### ✨ 本次亮点

- 行尾与编码：内置资源与全库统一 LF，语言包字节校验不再因平台差异本地通过、CI 失败；编码检查覆盖 CRLF、BOM 与非 UTF-8
- 门禁：新增 PHP 8.5 废弃函数静态检查与 OpenSSL 可用性前置检查，发布包卫生检查校验行尾规则与导出排除
- 兼容修复：移除 PHP 8.5 已废弃的 `curl_close` 调用，升级到 8.5 后不再出现废弃告警

## 2.1.0

> 2026-10-28 发布

本次发布：内置中英文语言包与默认配置，补齐应用启动、请求输入与加密等基础能力。

### ✨ 本次亮点

- 内置语言与配置：中英文语言包随包提供，`KernelBuilder` 默认装配并生成 `Translation\Language`，支持嵌套词条、`%name%` / `{:name}` / `sprintf` 占位符与请求语言检测；默认配置随包提供，新增 `Config\Store` 运行期覆盖与 `Kernel::configStore()`
- 应用装配：新增 `Application\Bootstrap`、`Services`、`Module` 与可选 `Router`，承接目录扫描、启动钩子、服务注册与控制器解析；`Application\Cli` 解析 `@a.b=值` 并兜底 `env.base.host` / `env.base.uri`
- 请求输入：新增 `Http\RequestInput` 聚合查询串、表单、JSON 请求体与命令行入参，`Picker::pick()` 按结构提取并补空
- 加密与请求：新增 `Security\Rsa::privateEncrypt()` / `publicDecrypt()` 与 `RsaPadding`；新增 `HttpClient\Curl` / `CurlResponse` / `CurlOptions`，以 URL 串发起请求、读取响应头与下载
- 时间与编码：新增 `Time::decompose/duration`、`TimeUnit`、`TimeOutput`、`TimeRangeOptions`、`Time::milliFormat/milliParse`、`Uuid::format`、`EncodeConvert`，时长、时间输出与编码转换改用枚举 / 值对象
- 1.6.1 对等：补齐 `File\Loader`、`Data\Cast` / `Hierarchy`、字段距离 / 首字母 / 除法 / 别名 / 转义、`Rsa::normalizePem`、`Http\BranchContext` / `XmlFormatter`、`Client::download`、`Time::range/change/relative`、`Encode` 嵌套编码等
- 其他能力：新增 `RandomCharset::Alpha`；`File\VideoInfo` 解析视频时长 / 分辨率 / 编码；`Security\LegacyToken` 读写 1.x 旧令牌；新增 `Cast::emptyToObject()` 与 `Merger::append()`

## 2.0.1

> 2026-10-28 发布

本次发布：发布包剔除协作元数据与 1.x 语言目录，配置目录缺失改为报错。

### ✨ 本次亮点

- 发布包：不再包含 `.tasks`、`.trae`、`.agents` 与 1.x 的 `app/language`
- 配置目录：`KernelBuilder::withConfigDir()` 对不存在的目录抛 `InvalidArgumentException`，避免静默得到空配置

## 2.0.0

> 2026-10-25 发布

本次发布：以不可变内核与纯静态类替代门面层，响应、错误与分发方式整体重做。

### 🚨 升级必读

- 门面与全局函数：移除 `\fxapp\*` 与 `\fxyin\*` 入口，改由不可变 `Kernel` 实例与 `Fxri\*` 纯静态类承担，不再提供转发入口
- 数字模式：点分模式号与整型 `type` 参数改为具名枚举与链式方法，旧调用方式不可用
- 响应结构：6 元位置数组改为 `Envelope` 固定四字段，`extend`、`time` 两个响应位移除
- 错误处理：错误由返回数组、`throwable()` 终止进程改为抛异常，交由接入层统一映射为信封
- 安装方式：由解压框架包到 `extend/fxri/base` 改为 Composer 包 `fxri/fxyin`，`autoload.php`、`Loader` 与 `\fxyin\App::init()` 不再提供
- 运行环境：最低 PHP 由 7.1 提升到 8.2，全仓使用 `declare(strict_types=1)`

### ✨ 本次亮点

- 组合根：`Kernel` 与 `KernelBuilder` 支持追加配置目录、注入 PSR-3 日志、翻译器、PSR-18 客户端与接入方适配器
- 参数填充：`Param\Shape` 以链式方法表达缺失 / 空白填默认或置空、按需 JSON 解码
- SQL 构造：`Sql\WhereBuilder`、`StatementBuilder`、`Expression` 与 `Dialect\MysqlDialect`，条件与语句对象化并携带绑定值
- 响应与渲染：`Http\Envelope`、`Responder`、`JsonFormatter`、`Renderer`、`View`，统一响应信封与输出渲染
- HTTP 与集成：`HttpClient\Client` / `ClientFactory` 对接任意 PSR-18 客户端；`Integration\ThinkPHP\ThinkPHPAdapter` 与 `ExceptionHandler` 提供容器适配与异常映射
- 路径修复：`File\Path::join()` 保留前导斜杠、盘符与协议头，绝对路径不再被降级，Linux 下 `Http\View` 可定位绝对路径模板
- 迁移文档：新增 2.0 迁移说明，逐项列出类映射、数字码对照、门面方法对照与不再提供的能力
