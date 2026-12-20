# 风音框架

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

## 1.6.1

> 2026-10-28 发布

本次发布：1.x 最终基线，仅含 PHP 8.4 兼容修复与文档收尾。

### ✨ 本次亮点

- 兼容性：修复 PHP 8.4 下隐式可空参数触发的弃用告警
- 文档：统一版权表述，补商标说明与 NOTICE 文件

## 1.6.0

> 2024-03-09 发布

本次发布：HTTP 请求按方法分流，协议识别兼容反向代理。

### ✨ 本次亮点

- 请求分流：GET 数据经 `\fxapp\Param::url` 并入查询串，仅 POST、PUT、PATCH、DELETE 才经 `strEncode()` 写入请求体
- 协议识别：兼容 `$_SERVER['SCRIPT_URI']`，缺少 `REQUEST_SCHEME` 时从 `SCRIPT_URI` 拆出 scheme，反向代理下不再误判为 http
- 项目定位：README 改写为「可接入任意 PHP 项目，内置诸多实用方法，轻量级 PHP 开发辅助框架」

## 1.5.0

> 2023-12-09 发布

本次发布：新增统一响应输出与请求透传，适配 PHP 8。

### ✨ 本次亮点

- 统一响应：新增 `\fxapp\Base::echo()` 与全局助手 `fxy_echo()`，按统一结构输出响应，为 2.0 `Http\Envelope` 的雏形
- HTTP 请求：`\fxapp\Service::http()` 增加 `$option = []` 请求选项，可透传 curl 参数；curl 默认限定 IPv4，规避双栈环境 IPv6 不可达超时
- 安全工具：`\fxapp\Safe::rsapem()` 为缺少头尾标记的密钥补齐 PEM；新增 `is_time()`、`is_ipv4()`、`is_ipv6()`、`is_url()`、`is_ip()` 校验
- 命令行：入参前缀由 `-` 改为 `@`，避免与 PHP 自身选项混淆
- 启动流程：应用初始化拆为 load 与 start 两段，语言包改为启动时统一加载
- 兼容与修复：适配 PHP 8 收紧的类型与函数签名告警；SQL 条件支持写入 null，修复 `whereFilter()` 大小写参数被忽略与空值 / 嵌套数组拼接顺序错乱

## 1.4.0

> 2022-10-17 发布

本次发布：通知与第三方服务层整体下线，字段处理补齐别名与转义。

### 🚨 升级必读

- 通知与第三方服务：`notify()`、`third()` 门面与 `app/config/notify.php`、`app/config/third.php` 一并移除，服务驱动 Email、Sms、Push、Flashsms 与第三方驱动 Alibaba、Baidu、Cma、Cup、Sina、Tencent、Tool、Yahoo 不再提供；依赖这些能力的项目需改用自建服务

### ✨ 本次亮点

- 字段别名：新增 `Data::fieldAlias()`，按别名层级重排字段
- 字段转义：新增 `Data::fieldEscape()`，批量转义字段值
- 类型判断：新增全局助手 `is_function()`，判定回调可调用性
- 配置加载：新增 `Base::load($file, $type = null)`，可按类型加载配置文件
- 数组与字符串：`merge()`、`cover()` 增加 `$cover`、`$type` 参数；`implode()`、`explode()` 增加 `$unique` 去重与 `$limit` 限长，`implode()` 支持反向拆分
- 时间格式化：`timeFormat()` 改为可传参数，格式化规则由调用方指定

## 1.3.0

> 2021-12-27 发布

本次发布：条件构造与字段处理补齐，数据门面接口统一。

### ✨ 本次亮点

- 条件构造：新增 `Data::whereFilter()` 按方法名与大小写拼装过滤条件、`whereAssemble()` 把条件数组拼装为 SQL 片段
- 层级与运算：新增 `Data::storeUpperLevel()` / `storeLowerLevel()` 递归取上下级数据、`fieldDivision()` 按字段做除法并保留精度
- 配置读取：门面补 `env()`、`branch()`，新增 `app/config/branch.php`、`app/config/facade.php`
- 服务器门面：`\fxapp\Server` 补 URL 设置与获取方法
- 接口统一：`fieldJson()` / `fieldText()` / `fieldDate()` 的模式参数统一为 `$param`；`array()` / `object()` 增加 `$filter`；`json()` 改为 `json($data, $type, $param)`；`Data` 门面的条件与字段方法统一走 `whereFilter()`
- 清理：删除 `updateCase()`、`updateParam()`，更新条件统一由 `whereAssemble()` 承担

## 1.2.0

> 2020-10-02 发布

本次发布：条件构造、参数补全与文本编解码补齐，视图门面落地。

### 🚨 升级必读

- 门面签名：改为变参透传，`config(...$vars)`、`env(...$vars)`、`cookie(...$vars)` 不再固定参数个数，按位置传参的调用需核对

### ✨ 本次亮点

- 条件构造：新增 `Data::where()`、`whereSafe()` 与 `insert()`
- 参数处理：新增 `Param::paramRepair()`、`paramEmpty($param, $type)` 参数补全与空值判定
- 文本处理：新增 `Text::timeRange()` 时间区间解析与 `strEncode()` / `strEncodeMerge()` / `strDecode()` / `strDecodeMerge()` 编解码
- 文件与视图：新增 `File::moveDirectory()` 目录移动、`View` 控制器与门面承接模板渲染
- 全局助手：新增 `fxy_config()`、`fxy_cookie()`、`fxy_env()`、`fxy_dump()`、`fxy_json()`、`fxy_lang()` 与 `is_json()`、`is_blank()`
- 配置与存储：新增 `frame/Cookie.php`、`app/config/env.php`、`app/store/common.php`
- 接口调整：`array()` / `object()` 增加层级限制，`merge()` / `cover()` 增补层级控制，语言包更名为 `base` / `env` / `phrase`

## 1.1.0

> 2020-05-24 发布

本次发布：全局函数改为类与门面，目录结构与内核重排。

### 🚨 升级必读

- 全局函数：`app/core/function/` 下 74 个带前缀函数改为 `app/controller/*` 控制器与 `facade/*` 门面，调用处需改用新入口
- 目录结构：`app/core/` 并入 `app/`，内核迁至 `frame/` 与 `frame/fxyin/`
- 内核类：移除 `Cache`、`Cookie`、`Db`、`Debug`、`Exception`、`Log`、`Request`、`Response`、`Session` 及配套缓存、配置、数据库、响应、文件驱动
- 启动入口：移除 `convention.php`、`helper.php` 与 `base.php`，改由 `autoload.php` 与 `\fxyin\App::init()` 启动

### ✨ 本次亮点

- 控制器：`app/controller/` 提供 `Base`、`Client`、`Data`、`File`、`Math`、`Param`、`Safe`、`Server`、`Service`、`Text`
- 门面层：`app/controller/facade/`，以 `Data`、`Text`、`Param`、`Safe` 为主要承载
- 内核：`frame/App`、`Config`、`Dir`、`Env`、`Facade`、`Lang`、`Loader`、`Service`
- 自动加载：`autoload.php` 自动加载与 `config.php` 全局配置

## 1.0.0

> 2020-05-24 发布

本次发布：首个版本，提供 74 个全局函数与完整内核。

### ✨ 本次亮点

- 全局函数：`app/core/function/` 74 个函数按前缀分组，覆盖数据库条件、格式转换、加解密、图片、系统信息与数组处理
- 统一响应与条件：`fsi_result()`、`fsi_param()` 统一返回结构与参数取值；`dqa_where()`、`dqa_make()`、`dqa_build()`、`dqa_safe()` 条件构造
- 加解密与令牌：`fcf_json()`、`fcf_crypt()`、`fcf_md()`、`fcf_rsapri()`、`fcf_rsapub()`、`fcf_token()`、`fcf_ipv()`
- 图片与系统信息：`fco_thumb()`、`fco_authcode()` 图片缩略与授权码；`ftc_system()`、`fts_ip()` 系统信息与 IP 归属
- 内核：`frame/fxyin/` 含 `App`、`Cache`、`Config`、`Cookie`、`Db`、`Debug`、`Dir`、`Exception`、`File`、`Lang`、`Loader`、`Log`、`Request`、`Response`、`Service`、`Session`
- 驱动与语言包：缓存 File / Redis、配置 Ini / Json / Xml、数据库 Mongodb、响应 Json / Xml、文件 Image；中英双语语言包与 `app.php`、`notify.php`、`third.php`
