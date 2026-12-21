[English](./README.md) | [简体中文](./README.zh-Hans.md)

-----

Daemon、Terminal 和 Web 均面向 .NET 11。构建宿主需要 .NET 11 SDK，运行 Web 需要 ASP.NET Core 11 运行时，运行 Daemon 和 Terminal 需要 .NET 11 运行时。

## 宿主

目前应用程序按宿主类型分为以下三种：

- 终端应用 _(**T**erminal)_
	> 通过控制台运行，适用调试。

- 后台应用 _(**D**aemon)_
	> 编译和部署需要指定操作系统平台，由特定的容器进行托管运行。
	> - _**L**inux/**U**nix_ 系统中由 _systemd_ 进行托管，需要部署对应的 `*.service` 文件；
	> - _**W**indows_ 系统中由服务控制器进行托管，需要以 _管理员_ 模式运行；
	> 	- 使用 [_install.cmd_](./daemon/install.cmd) 脚本安装服务；
	> 	- 使用 [_uninstall.cmd_](./daemon/uninstall.cmd) 脚本卸载服务；

- 网站应用 _(**W**eb)_
	> 表示 _**W**eb_ 后台应用程序，通常按站点进行划分，常用站点：
	> - 管理端 _(administration)_
	> - 商家端 _(business)_
	> - 客户端 _(customer)_
	> - 伙伴端 _(partner)_
	> - 网关端 _(gateway)_
	> - 设备端 _(iot)_

## 框架兼容性

各宿主面向 .NET 11。使用事务时，Core 8.8.0、Web 8.3.0、Plugins 8.2.0 和 Plugins.Web 8.2.0 应与 Data 8.3.0 及其对应驱动配套使用。Web 部署使用 Discussions 和 Discussions.Web 1.1.0。宿主统一提供共享基础程序集，插件目录中请勿放置这些程序集的私有副本。

存在相邻的 `framework` 仓库时，构建默认使用本地框架输出。如需使用 NuGet 包，先配置包含所需版本的包源，在还原和构建时均传入 `-p:ZongsoftFrameworkPathReferenced=false`。

## 部署

宿主项目将 Main.plugin（Terminal 另含 Terminal.plugin）复制到构建及发布输出。本地框架引用从框架源码取清单，包引用从匹配版本的 Zongsoft.Plugins 包取清单。Web 部署从构建输出复制 Main.plugin 到站点插件目录；Daemon 和 Terminal 随构建目录交付基础清单，不再单独通过 NuGet 提取清单。

插件只查找一个配置入口：先使用与 `.plugin` 文件同名的 `.option`，不存在时才尝试 `<plugin name="…">.option`；两者都不存在则不加载配置。不会合并两个入口，也不会扫描后缀文件；已找到的入口解析失败时直接报错。daemon、terminal 和 Web 宿主均通过无参 `LoadConfiguration()` 先加载应用名对应的 `.option`；入口程序集名不同时再追加加载其同名 `.option`。Web 随后加载 `web.option`，后加载的文件覆盖前面同名键。运行时 environment、host、site 不参与文件选择。

配置片段通过入口中的 `<?import path="…" required="false"?>` 显式导入，路径相对于声明文件。放在文件末尾的导入覆盖前面同名键；`required="false"` 只允许文件缺失，不忽略格式错误。插件环境片段命名为 `Name-${environment}.option`，网络片段命名为 `Name-${environment}-${network}.option`；主入口导入环境片段，环境片段再导入网络片段。普通 XML 导入路径不解析部署变量；模板须在部署时生成具体路径。

部署清单仅复制本次选中的环境和网络片段，同一部署目录只保留一套环境和网络配置。配置更新遵循部署工具的覆盖策略，无需先用 `delete:` 删除目标文件；部署清单不承担历史配置清理。普通入口可声明多个可选环境导入，仅加载部署目录中实际存在的片段。新增配置时应同步维护导入和对应部署项。`app.option.template` 按入口程序集名生成宿主配置，Web 对应 `Zongsoft.Hosting.Web.option`；`web.option.template` 生成独立的 `web.option`，声明本站点的 Web 配置，无需导入公共宿主配置。清单只列出有实际资产或模板生成来源的配置，不为不存在的文件预留复制、导入或删除项。

daemon、terminal 仅使用 `Microsoft.NETCore.App`，部署通用 `Zongsoft.Diagnostics`，通过 OTLP → Collector → Prometheus 导出指标。`Zongsoft.Diagnostics.Web` 及其 Kestrel 依赖只部署到 Web 宿主。依赖版本为 Diagnostics 2.1.0、Diagnostics.Web 2.0.0；正式部署前先提供相应构建包。

所有宿主统一渲染 `Zongsoft.Diagnostics.option.template`。方案 `.env` 默认 `[diagnostics.telemetry] enabled=true`；各 Web 站点 `.env` 在导入方案后设为 `enabled=false`，运行时不执行禁用的 OTLP 导出器，再由 `Zongsoft.Diagnostics.Web.option.template` 添加 Prometheus 导出器。公共模板的 `server` 设置 Collector：default 为 `http://127.0.0.1:4317`，container 为 `http://otel:4317`。Web 的 `[diagnostics.prometheus] server/port` 默认 `127.0.0.1:9465`，container 监听 `0.0.0.0`，可经 Nginx 暴露 `/metrics`。这组宿主模板只启用指标，追踪须另配后端。Collector/Prometheus 的 YAML、自定义模板及清单用法见 [.containerized 配置说明](.containerized/README.zh-Hans.md)。

公共 Diagnostics 模板现使用 `driver="opentelemetry"`；Console 导出器使用 `driver="opentelemetry.console"`。设置由插件内部强类型解析；旧驱动名 `telemetry`、`OpenTelemetry`、`Console` 仍兼容。`exporter.name`、`diagnostics.telemetry` 和 `diagnostics.logging` 变量名称保持不变。无效类型、超范围时间及非法批量参数会在导出器配置时失败；参数和默认值见 [Diagnostics 设置说明](https://github.com/Zongsoft/framework/blob/main/Zongsoft.Diagnostics/README.zh-Hans.md#强类型导出设置)。新配置须与包含此次改造的 Diagnostics 插件一起部署。

Web 范例通过 gRPC/HTTP2 在 `http://*:4317/opentelemetry` 接收 OTLP 数据，可设置 `[diagnostics.server] port` 或覆盖完整 `url`。接收监听与 `[diagnostics.telemetry] server` 的出站 Collector 地址独立；同一台机器的不同接收服务需要使用不同端口。

日志使用独立的 `[diagnostics.logging] enabled/server/protocol`，默认关闭；server 默认引用最终 `diagnostics.telemetry:server`，protocol 默认 grpc。启用后公共模板生成的 `<logs>` 自动导出 Microsoft `ILogger` 日志，级别沿用宿主 `Logging:LogLevel`。Web 关闭 OTLP 指标不影响日志开关。接收端须支持 OTLP 日志；现有 Collector YAML 仍只配置指标，使用它接收日志前须增加 logs 管线及日志后端。Zongsoft 自有日志尚未接入。修改后重新部署配置并重启宿主。

Aliyun 使用唯一的公共模板 `Zongsoft.Externals.Aliyun.option.template`，部署时生成完整的 `Zongsoft.Externals.Aliyun.option`。方案 `.env` 的 `[aliyun]` 定义全量默认设置，选中的 `<environment>-<network>.env` 在同一 `[aliyun]` 节中覆盖凭据、内外网访问和资源差异，未覆盖的设置沿用默认值。变量合并后再渲染模板，最终配置只包含当前组合选中的 OSS 桶、消息队列和主题；不再生成或导入 Aliyun 环境配置片段。

宿主程序初始化运行环境，业务功能由 `plugins/` 中的插件及配置、证书等配套文件提供。

在 hosting 根目录运行 [`deploy.cmd`](deploy.cmd)，从自动发现的宿主菜单中选择源目录。部署和打包脚本扫描调用时的当前目录及其子目录，将同时包含 `.deploy` 文件和 `Zongsoft.Hosting.Daemon.csproj`、`Zongsoft.Hosting.Terminal.csproj` 或 `Zongsoft.Hosting.Web.csproj` 的目录列为宿主。`daemon`、`terminal`、`web/default` 以及新增站点都会自动列出；跳过隐藏目录、目录链接、`bin`、`obj`、`packages` 和 `node_modules`。也可以运行 `deploy.cmd web/default` 预选源目录，相对路径基于调用时的当前目录，也支持绝对路径。脚本依次询问方案、环境、网络、编译配置、平台和架构，进入所选宿主执行 Cake，再通过 `dotnet deploy --source:<宿主> --output:<目标>` 执行该宿主的 `.deploy`。

本地 Debug 调试可直接运行 [daemon/deploy.cmd](daemon/deploy.cmd)、[terminal/deploy.cmd](terminal/deploy.cmd) 或 [web/default/deploy.cmd](web/default/deploy.cmd)。这些快捷脚本调用根目录 `deploy.cmd <source> --local`，源目录固定为脚本所在宿主，自动使用 `configuration=Debug`、`platform=windows`、`architecture=x64`，框架沿用现有默认值，不再提示这些项，并使用 `--overwrite=alway` 始终覆盖。只保留方案、环境和网络提示及原有默认值；从其他目录调用也不会改变所选宿主。

宿主菜单按目录层级显示，只有实际宿主带编号；`web` 等父目录仅作为分组标题，方向键会跳过它们。部署和打包一次选择一个宿主，例如：

```text
1. daemon
2. terminal
web
  3. default
```

每次部署只使用一个环境和一种网络。网络 `internal`/`external` 决定服务连接方式；编译配置（Debug/Release）和目标平台分别选择，普通根入口默认 Release 和 Linux。deployer 不固化这些组合或输出目录。脚本沿用 daemon/terminal 的 `bin/${edition}/${framework}` 和 Web 的宿主根目录作为输出；直接调用工具时可任意指定 `--output`。部署器只处理 `.deploy` 声明的资产，宿主编译由 Cake 完成。

根目录部署和本地 Debug 快捷入口都使用 `--overwrite=alway`（部署器的始终覆盖枚举，不接受 `true`）；两者都使用 `--prerelease:true --verbosity:quiet`。构建或部署失败立即停止，显示失败阶段和原始退出码。部署成功后返回 0。制作安装包时单独运行根目录 [`pack.cmd`](pack.cmd)。脚本不改变调用者的目录和环境。

`deploy.cmd`、`pack.cmd`、`containerize.cmd` 和 `migrate.cmd` 分别通过 Windows PowerShell 调用同名的 [`deploy.ps1`](deploy.ps1)、[`pack.ps1`](pack.ps1)、[`containerize.ps1`](containerize.ps1) 和 [`migrate.ps1`](migrate.ps1)。各 PowerShell 入口负责对应工具的流程与参数，通过点加载 [`.shared.ps1`](.shared.ps1) 共用标题、提示、菜单、宿主发现、工具执行和错误处理；共享脚本不分发工具操作，加载时不启动任何工具流程。

界面使用青色分区标题、输入框下方的灰色提示、菜单选中行高亮以及执行摘要。使用上下方向键或 Home/End 选择，Enter 确认，菜单中按 Esc 取消（退出码 2）。输入或输出被重定向时使用编号菜单，留空选择默认项，输入耗尽则在执行前取消。输出重定向时不含颜色控制符，设置 `NO_COLOR` 可关闭控制台颜色。部署和打包在交互模式下成功和失败均等待按键，重定向模式不暂停。

不再询问 Framework。脚本读取 hosting 根目录 `.env` 顶层 `framework` 的字面值，并统一传给 Cake、部署器和打包器，本地 Debug 快捷入口也使用该值。此项应填写目标框架名，不使用模板表达式。其余 `.env` 变量和导入仍由工具处理，脚本不会将整份文件导出为进程环境变量。

部署和打包的 Scheme 菜单列出 hosting/.deploy 直属、名称不以 `.` 开头的目录；存在 `default` 时默认选中它，否则选中按名称排序后的首项。升迁脚本复用相同的 Scheme 菜单。Environment 提供 Development、Test、Production，传给工具及配置路径的值保持小写；进程 `Environment` 匹配选项时预选该项，否则预选 Development。Network 默认 internal。

打包身份放在宿主 `.env` 的 `[application]` 中；脚本显式传入 `${application:name}`、`${application:title}`、`${application:daemon}`。daemon 为 `zongsoft.daemon`，terminal 为 `zongsoft.terminal` 并禁用服务；Web 的入口名为 `Zongsoft.Hosting.Web`、标题为 `Zongsoft.Web`、服务名为 `zongsoft.web`。服务接收 Environment 和 DOTNET_ENVIRONMENT，Web 另接收 ASPNETCORE_ENVIRONMENT。

部署工具的语法、模板、计划和锁定说明见 [deployer 中文文档](https://github.com/Zongsoft/tools/blob/main/deployer/README.zh-Hans.md)。

### 本地插件验证与常见启动问题

业务功能通过插件及配置接入，宿主 Program 不需要引用每个实现类。业务代码优先依赖 Core/模块公共接口，通过 `ApplicationContext.Current.Services`、应用自定义的 `Module.Current.Services` 或配置选定的提供者取得实现。完整示例见 [Core 服务定位](https://github.com/Zongsoft/framework/blob/main/Zongsoft.Core/README.zh-Hans.md)与[插件部署指南](https://github.com/Zongsoft/framework/blob/main/Zongsoft.Plugins/README.zh-Hans.md)。

1. 准备独立部署目录，确认清单与启动工作器，仅放入所需插件和测试配置。
2. 构建或发布相容的启动器；复制调试输出时保留 `*.deps.json`、`*.runtimeconfig.json`、依赖 DLL、`runtimes/` 及资源目录，不能只复制主 DLL。
3. 从部署目录运行。默认内容根取决于工作目录；在其它目录执行 DLL 的绝对路径，不会自动把内容根切换到 DLL 所在目录，可能报告 `plugins` 不存在。
4. Windows 终端宿主需要有效控制台句柄。交互式终端或 PTY/ConPTY 可用；无控制台的管道启动可能报“句柄无效”。后台无人值守场景使用 daemon/Web 启动器。
5. 先验证插件列表、配置读取与服务定位，再连接授权的本地基础设施。记录预期与实际结果，不打印凭据或业务数据。
6. 用 `exit -yes` 退出终端宿主；仅清理本次验证的数据和自行启动的资源。

🚨 插件加载成功不等于运行依赖齐全。宿主 Core 过旧可能在服务扫描时报程序集找不到；缺少 `runtimes` 会导致平台依赖加载失败；共享 SDK 被传递依赖覆盖则可能在第一次调用时报缺少方法。保留第一条错误，核对**最终部署文件**而不是只看项目引用或构建成功。

终端启动代码附加 `host=terminal`、`site=daemon`。这些值仍用于应用上下文，但不再参与选项文件筛选；部署器的 `--site` 与宿主启动参数属于不同阶段。

最小 HTTP 验证见[解耦 Web 插件示例](https://github.com/Zongsoft/framework/blob/main/Zongsoft.Plugins.Web/README.zh-Hans.md)。控制器发现不会补出缺失的路由模板：默认宿主使用 `MapControllers()`，应检查实际响应而不仅是插件列表。手工部署原生插件时，保留 `runtimes/` 可能是必要条件，却不一定足够；还要核对原生搜索布局。Windows x64 SQLite 探针需要让匹配架构的 `e_sqlite3.dll` 位于 SQLite 托管组件旁。

### 部署文件

`hosting/daemon/.deploy`、`hosting/terminal/.deploy`、`hosting/web/default/.deploy` 定义需要部署的文件。方案目录由其中的 `${scheme}` 引用选择，工具不认识 `.deploy/` 目录的特殊含义。

### 配置复用

```text
hosting/
  .env                         # 供显式导入的通用变量
  deploy.cmd
  pack.cmd
  .deploy/
    .env                       # 方案显式导入的公共连接表达式
    .shared/                   # app、Web、诊断、Aliyun 的 *.template
    default/
      .env                     # 方案值及显式导入
      development-internal.env
      development-external.env
      production-internal.env
      production-external.env
      test-internal.env
      test-external.env
      migration/               # 升迁输入
    container/
      .env                     # 继承默认组合并覆盖容器服务地址
  daemon/
    .env                       # 导入公共变量和方案，再声明宿主值
    .deploy
  terminal/
    .env
    .deploy
  web/
    .env                       # Web 公共变量
    default/
      .env
      .deploy
```

工具只读取所选 source 目录直属的 `.env`（migrator 使用工作目录）。各宿主先通过 `#@import ../.env` 导入公共配置：daemon、terminal 直接导入 hosting 根配置，Web 站点先导入 `web/.env`，再由它导入 hosting 根配置；随后宿主导入所选方案并声明自己的值。

`hosting/web/.env` 的 `[web]` 节提供 `url=http://*:8069/` 和 `protocols=http1`。部署将这些值和 zongsoft.tools.binding 处理指令写入 `web.option`；Packager 与宿主读取同一配置，不再添加 `--urls`。该文件由 `.deploy/.shared/web.option.template` 在每次部署时生成，并由 `web/.gitignore` 忽略。

例如 `hosting/daemon/.env`：

```ini
#@import ../.env
#@import ../.deploy/${scheme}/.env

host=daemon
site=daemon

[application]
name=zongsoft.daemon
title=Zongsoft.Daemon
daemon=zongsoft.daemon
```

`hosting/.deploy/.env` 先显式导入 hosting 根目录的 `../.env`，再声明公共连接表达式，使方案指令能够解析默认的环境、网络值。`hosting/.deploy/default/.env` 导入该公共文件，定义方案值后通过 `#@import ${environment}-${network}.env` 选择唯一组合。这些导入文件不自动搜索自己的祖先 `.env`。同一 Profile 中后面的同名声明覆盖前面的声明；项目可以在导入后覆盖方案值，也可以将导入放在后面，让方案覆盖项目值。工具不规定项目与方案的固定顺序。

default 方案的 `.env` 提供公共服务连接表达式所需的完整基础设置，包括本地 `network:server` 和 Aliyun `intranet` 默认值。每个 `<environment>-<network>.env` 完整列出所有远程基础服务的地址、受支持的端口、用户名、密码、令牌或访问密钥，即使与默认值相同也显式列出；字符集、超时、压缩等通用设置保留在 `.env`。六个文件覆盖 development、test、production 与 internal、external 的组合。每个组合文件在 `[network]` 中定义公共主机 `server`，共用该主机的服务通过 `${network:server}` 引用它，并保留各自的 URL 协议、端口和路径；独立主机服务保留自己的地址。container 方案继承 default 选中的组合，再覆盖容器服务地址。补充服务默认项不会启用相应插件或启动服务；使用前应配置其地址和凭据。

公共模板保留配置结构，变量保留配置值。例如 `.deploy/.shared/app.option.template` 使用 `${mysql:connection#xml}`，连接表达式定义在 `.deploy/.env`，服务地址等值定义在方案中。`#xml` 处理 XML 特殊字符；变量仍由 Core 递归求值。`.env` 不部署，模板输出移除 `.template` 后缀或使用 `.deploy` 指定的名称。

数据库连接覆盖 `Zongsoft.Data/drivers` 的全部八种驱动。`.deploy/.env` 保存连接表达式，`.deploy/default/.env` 保存方案值，`app.option.template` 写入 `/Data/connectionSettings`。默认连接仍为 MySQL 的 `Zongsoft`，其余连接名为 `Zongsoft.<driver>`；使用相应连接时须在宿主 `.deploy` 中部署对应驱动插件。

| 变量命名空间 | driver | 连接设置依据与差异 |
| --- | --- | --- |
| `mysql` | `MySql` | [MySqlConnectionSettings](https://github.com/Zongsoft/framework/blob/main/Zongsoft.Data/drivers/mysql/src/Configuration/MySqlConnectionSettings.cs) |
| `postgres` | `PostgreSql` | [PostgreSqlConnectionSettings](https://github.com/Zongsoft/framework/blob/main/Zongsoft.Data/drivers/postgres/src/Configuration/PostgreSqlConnectionSettings.cs)：独立 `Port`，默认 5432 |
| `mssql` | `MsSql` | [MsSqlConnectionSettings](https://github.com/Zongsoft/framework/blob/main/Zongsoft.Data/drivers/mssql/src/Configuration/MsSqlConnectionSettings.cs)：完整端点放在 `Server`，没有独立 `Port` 设置 |
| `sqlite` | `SQLite` | [SQLiteConnectionSettings](https://github.com/Zongsoft/framework/blob/main/Zongsoft.Data/drivers/sqlite/src/Configuration/SQLiteConnectionSettings.cs)：`Database` 为文件路径，示例 `ReadWriteCreate` 允许创建缺失文件 |
| `duckdb` | `DuckDB` | [DuckDBConnectionSettings](https://github.com/Zongsoft/framework/blob/main/Zongsoft.Data/drivers/duckdb/src/Configuration/DuckDBConnectionSettings.cs)：只定义 `Database`，映射到提供程序的 `DataSource` |
| `clickhouse` | `ClickHouse` | [ClickHouseConnectionSettings](https://github.com/Zongsoft/framework/blob/main/Zongsoft.Data/drivers/clickhouse/src/Configuration/ClickHouseConnectionSettings.cs) |
| `tdengine` | `TDengine` | [TDengineConnectionSettings](https://github.com/Zongsoft/framework/blob/main/Zongsoft.Data/drivers/tdengine/src/Configuration/TDengineConnectionSettings.cs) |
| `influx` | `Influx` | [InfluxConnectionSettings](https://github.com/Zongsoft/framework/blob/main/Zongsoft.Data/drivers/influx/src/Configuration/InfluxConnectionSettings.cs)：InfluxDB 3 的完整 URL、`Token`、`Organization`、`Precision` |

新增服务器数据库的密码和 Influx Token 留空，由方案填写。SQLite、DuckDB 的相对文件路径由运行时数据库提供程序解释，不相对于部署源目录；它们不需要服务器或账号。这两种本地数据库无需在组合文件中增加条目。MySQL、PostgreSQL、ClickHouse 和 TDengine 使用独立端口，默认分别为 3306、5432、8123 和 6041；TDengine 连接采用 WebSocket；公共连接表达式包含这些端口变量。

S3 文件系统使用 `[amazon.s3]` 和 `${amazon.s3:connection}`，模板写入 `/Externals/Amazon/connectionSettings`，驱动名为 `amazon.s3`。字段以 [S3ConnectionSettings](https://github.com/Zongsoft/framework/blob/main/externals/amazon/src/IO/Configuration/S3ConnectionSettings.cs) 为准：`Server`、`Region`、`AccessKey`、`SecretKey`、`AccountId`、`Client`、`Timeout`。默认方案指向网络地址的 9000 端口，并复用 hosting 根 `.env` 的 `${rustfs:access_key}`、`${rustfs:secret_key}`。AWS S3 方案可将 server 留空，配置 region 和凭据；自定义 server 会由驱动自动启用路径式寻址。Bucket 属于 `zfs.s3:/<bucket>/<key>` 路径，不是连接参数。

Etcd 使用 `[etcd]` 和 `${etcd:connection}`，模板写入 `/Externals/Etcd/connectionSettings`，驱动名为 `Etcd`。连接字段按 [EtcdConnectionSettings](https://github.com/Zongsoft/framework/blob/main/externals/etcd/src/Configuration/EtcdConnectionSettings.cs) 及客户端创建流程提供 `Server`、`Port`、`UserName`、`Password`；默认端口 2379，账号密码留空。server 可覆盖为逗号分隔的端点列表。键命名空间仍由应用设置 `EtcdService.Namespace`，连接名不充当键前缀。

消息队列连接统一使用 `messaging.mqtt`、`messaging.kafka`、`messaging.rabbitmq`、`messaging.zeromq` 和 `messaging.redis` 命名空间。`.deploy/.env` 定义连接表达式，方案 `.env` 提供具体值，`app.option.template` 将它们写入 `/Messaging/connectionSettings`。默认方案为新消息队列提供本地示例：Kafka 使用 9092 端口及 Plaintext，RabbitMQ 使用 5672 端口、`/` 虚拟主机和默认 guest 账号，ZeroMQ 使用 7969 发现端口；按实际方案覆盖。 Redis 缓存和消息连接均提供可选用户名。Redis、MQTT、Kafka 将端口写入 `server`；SQL Server 的 `server` 保存完整端点，S3、Influx 使用 URL；RabbitMQ、Etcd、ZeroMQ 使用独立端口字段。ZeroMQ 的发现、控制、入站和出站端口均在各组合文件中列出。

三个宿主都渲染 `.deploy/.shared/Zongsoft.Messaging.ZeroMQ.option.template` 作为插件客户端配置，替换包内会将宿主连接覆盖为回环地址的示例。`daemon` 宿主运行独立 ZeroMQ 服务端，并额外渲染 `Zongsoft.Messaging.ZeroMQ-daemon.option.template`。daemon 模板在 `/Messaging/ZeroMQ/Server` 声明单个服务端，设置 `name="QueueServer"`、`enabled="true"` 和 `storage="QueueServer"`。Control、Incoming、Outgoing、Discovery 使用完整的 `tcp://0.0.0.0:<port>` 地址，端口分别来自 `messaging.zeromq:control`、`incoming`、`outgoing`、`port`（默认 32100、32101、32102、7969）。四条 `zongsoft.tools.binding` 指令读取同一组服务端设置，并以 `enabled:true` 筛选；部署模板中的 `\${this.*}` 使用转义，使生成的 option 保留 `${this.*}` 供绑定求值。Control 与 Storage 必须同时配置，存储工厂须能解析名为 `QueueServer` 的 Redis 连接。客户端对四种角色使用发现服务的主机地址，因此应按原端口号发布全部四个 TCP 端口。普通的 `Zongsoft` Redis 连接不能替代服务端按名称查找的存储连接。daemon 进程环境应设置稳定的 `ZONGSOFT_MESSAGING_STORAGE_IDENTIFIER`，让重建 daemon 后仍使用相同的 Redis 存储分区。

`container` 方案仅保留 `.deploy/container/.env`，先导入 `default` 的完整设置及选中的 `<environment>-<network>.env`，再将 Redis、MySQL、RustFS 和 Etcd 地址覆盖为容器服务名。共享模板使用合并后的变量生成宿主及基础服务配置；端口、凭据以及部署在其它主机上的服务端点继续继承所选组合。该方案的 ZeroMQ 客户端使用 `zongsoft.daemon`；`daemon/.env` 将自身客户端地址覆盖为 `127.0.0.1`，因为服务端就在当前进程中。容器 Web 和本地 Debug Web 可以共用这个 daemon：容器客户端使用服务名，默认本地方案通过回环地址访问发布的 TCP 端口。制作包含 daemon 的交付物前，先完成它的部署和打包。

Aliyun 部署一份完整配置；选中的 `<environment>-<network>.env` 在 `[aliyun]` 节中提供凭据、桶、账号、队列、主题及 `aliyun:intranet`。这些值在模板渲染前覆盖方案默认值，未覆盖的设置沿用默认值。默认方案保留本地示例服务地址；实际方案应按网络设置各服务地址。编译配置不再承担网络选择。普通的安全、Hangfire 等可选配置仍可按 `.deploy` 中路径提供。

新增方案时，在 `.deploy/<scheme>/` 放置它的 `.env`、`<environment>-<network>.env` 组合文件，以及证书、插件或其它独有资产；复用 `.shared` 模板。必要时提供 `${host}.deploy`、Web 的 `${site}.deploy` 扩展文件。共享证书也可以放在 `.shared/certificates/`，由 `.deploy` 明确引用。环境和网络不是额外的强制目录层级。

直接部署示例（只部署声明的资产）：

```powershell
dotnet deploy --source:daemon --output:'bin/${edition}/${framework}' --scheme:default --environment:production --network:internal --edition:Release --platform:linux --architecture:x64 --prerelease:true
```

`--source` 相对于调用目录；本地相对输入和 `--output` 相对于 source，`.deploy` 内部及 import 路径相对于声明文件。可加 `--dry-run --report:plan.json` 先查看计划；报告路径也基于 source。

共享应用模板的默认数据库连接为 `Zongsoft`（MySQL）；其他数据库使用 `Zongsoft.PostgreSql`、`Zongsoft.MsSql` 等独立名称，按需由应用选用。不要用 `Zongsoft#...` 表示备选数据库，`#` 表示同一数据源组，会将这些连接一并加入默认查询。

### 部署工具

在运行 `deploy.cmd` 脚本之前必须确保 `deploy` 工具已经安装，可通过下面命令查看已安装的全局工具：
```bash
dotnet tool list -g
```

如果尚未安装 `deploy` 工具，可通过下面命令进行全局安装：
```bash
dotnet tool install -g zongsoft.tools.deployer
```

如果已经安装了 `deploy` 工具，可通过下面命令进行升级更新：
```bash
dotnet tool update -g zongsoft.tools.deployer
```

> 💡 有关 **Z**ongsoft.**T**ools.**D**eployer 部署工具的更多内部原理与实现，请访问该项目的开源网址：[https://github.com/Zongsoft/tools/deployer](https://github.com/Zongsoft/tools/tree/main/deployer)

-----

> 💡 如果需要本地编译调试 _**Z**ongsoft_ 框架[源码](https://github.com/Zongsoft/framework)，建议安装 [_**C**ake.**T**ool_](https://cakebuild.net/docs/getting-started/setting-up-a-new-scripting-project) 工具：
> ```bash
> dotnet tool install -g cake.tool
> ```

## 安装包与升迁包

### 准备工具和共享变量

安装包由 [packager](https://github.com/Zongsoft/tools/tree/main/packager) 的 `dotnet-pack` 制作；升迁归档由独立 [migrator](https://github.com/Zongsoft/tools/tree/main/migrator) 的 `dotnet-migrate` 制作。按需安装或更新对应全局工具：

```powershell
dotnet tool install -g Zongsoft.Tools.Packager
dotnet tool install -g Zongsoft.Tools.Migrator
# 已安装时使用 dotnet tool update -g <工具包名>
```

在 hosting 根目录 `.env` 的根层设置 `framework`，例如：

```ini
framework=net11.0
```

工具按显式命令选项、源目录直属的 `.env` 及其显式导入（migrator 为工作目录）、进程环境变量的优先级查询；deployer 还在命令选项之后查询目标应用的 appsettings。仅当普通来源全部未命中时，Core 才查询描述符默认值。所有变量（包括 `framework`）的显式 null 或空字符串都表示查询成功并阻止回退，必要值由使用它的业务操作校验。`.env` 通过 Core `Profile.ToVariables()` 提供原始变量：`[mysql] root_password` 用 `${mysql:root_password}` 引用；多级章节以点号连接为命名空间，条目名的点号和连字符转换为下划线。工具明确启用变量回退；具名引用先查询当前命名空间的全部来源，再逐级进入父命名空间及全局。同一命名空间内按上述来源顺序首次命中即生效，包括 null；只有全局普通查询也全部失败后，才使用已声明的命令默认值。

模板统一使用 Core `${name}` / `${namespace:name}` 语法和转义规则。路径优先相对路径，绝对路径使用 `/`。`#@import ../.shared/${product}.env` 在读取到该指令时求值，每条指令导入一个完整路径；可引用显式命令选项、当前文件此前读入的条目及已完成的导入，不能引用后续声明。Profile 本身保留原始值。

在当前 PowerShell 窗口中准备部署用的环境变量，再进入目标宿主目录：

```powershell
$env:Environment = 'development'
Set-Location D:/Zongsoft/hosting
.\deploy.cmd
```

根目录脚本从 Development、Test、Production 中选择环境。进程 Environment 匹配选项时预选该项，否则默认 Development；传给工具的值为小写。

### 容器交付

制作工具通过既有 Profile 变量流程复用 hosting 根目录的 `.env`。在 .container 清单和模板中使用显式变量引用即可复用配置；CMD 不解析 .env，也不导出凭据。

内置 MySQL 模板将 `.env` 的 `[mysql] root_password` 映射到 `MYSQL_ROOT_PASSWORD`。组件中的显式 `settings=root-password=...` 或 `environment!MYSQL_ROOT_PASSWORD=...` 可覆盖它；其它设置仍需显式变量引用或模板绑定。

另行安装或更新全局 `Zongsoft.Tools.Containerizer` 工具。`containerize.cmd` 直接调用 PATH 上的 `dotnet-containerize`，不探测工具位置；本地编译及全局安装方式见 [制作工具 README](https://github.com/Zongsoft/tools/tree/main/containerizer)。

执行 `.\containerize.cmd`，可选择完整制作、`plan`（只生成可编辑清单）、`make`（依据清单制作）或 `run`（本机预演交付包）。新建选择保留原有发行版、架构和引擎菜单；脚本不逐项询问服务参数。在 `.containerized/.settings` 维护默认设置，需要本次单独调整时编辑生成的 `.container`。

```cmd
containerize.cmd plan
containerize.cmd make .containerized\zongsoft@1.0-x64.container
containerize.cmd plan .containerized\zongsoft@1.0-x64.container --version:1.1
containerize.cmd make .containerized\zongsoft@1.0-x64.container --version:1.1
```

使用 `containerize.cmd --refresh` 进入原菜单，可在本次完整制作或 make 中重新准备公共运行环境；plan/run 不刷新，无参数仍默认复用。也可直接执行 `containerize.cmd make FILE.container --version:1.1 --refresh`。选项不写入 `.container`，不修改基础服务固定摘要；应用安装包仍每次重新制作镜像。


最后两行是制作新发行版的两种替代方式。子命令后提供输入及选项时直接执行，跳过新建提示；单独传入 `.container` 仍作为 make 简写。交互 make 按文件名排序列出 `.containerized` 目录中的全部 `*.container` 文件（不递归子目录），最后一项为手动输入路径；只有选择末项才询问路径，没有找到文件时仅显示该项。选定清单后，可输入新的发行版本。直接运行 `containerize.cmd make` 且未提供路径时也显示此菜单。沿用清单保存的选择；交互复用清单只询问新发行版本；引擎覆盖可使用直接参数。source 固定为 hosting 目录，output 固定为 `.containerized`；脚本退出时恢复调用者目录及环境。

完整制作、plan 或 make 执行结束后，脚本显式显示成功提示，或失败提示及工具原始退出码，并保留工具的具体诊断输出。交互模式下成功与失败均等待按键后结束，便于检查结果；输入或输出重定向时不暂停，输入耗尽则在执行前取消。

脚本按操作选择、交付设置、输入与执行结果分区显示。标题使用加粗青色，辅助说明与按键提示使用灰色，菜单选中行带背景高亮；成功、告警、错误分别使用绿、黄、红色并带明确状态标记。默认值/按键说明显示在文本输入项下方，并与字段名左侧对齐，光标紧跟字段名和冒号后的空格（例如 `Application name: `）；按 Enter 进入下一项，连续输入项之间保留一个空行。重定向输出保持纯文本，控制台中可设置 `NO_COLOR` 禁用脚本颜色。方向键、Esc 返回、字面路径、直接传参及工具退出码沿用既有行为。

新建交付物时，升迁目录菜单提供三个选项：无升迁（默认）、hosting 目录下的 `.migration`、手动输入。手动输入留空或仅输入空白也表示不启用升迁；输入时按 Esc 返回该菜单。

新建默认应用名 `zongsoft`、Debian 13、x64、自动引擎以及离线 bootstrap/镜像。发行版本留空使用日期版本；已有交付包不覆盖。事先用 deploy.cmd/pack.cmd 准备安装包，以 migrate.cmd 准备升迁；脚本不编译宿主，也不制作升迁。容器交付时将 `pack.cmd` 的 Migration 留空，在 `containerize.cmd` 中选择 `.migration`，由 Containerizer 在基础服务就绪后执行升迁；Packager 集成升迁用于直接安装应用包。

随后先逐行输入基础服务（如 redis、mysql、rustfs、otel 或 prometheus），留空结束；再从自动发现的分层宿主菜单中选择应用。Space 勾选/取消宿主，Enter 确认；可选多个宿主，也可不选以仅制作基础服务。重定向时输入逗号分隔的宿主编号（如 `1,3`）或完整相对路径，留空表示不选宿主。基础服务和宿主至少选择一项；`web` 等分组不能选择。

宿主菜单与部署/打包共用发现规则，传给工具的仍是 `web/default` 等完整相对路径。显式安装包或其它目录可通过 `containerize.cmd plan <输入> ...` 等直接命令传入；已有 `.container` 从 make 菜单选择。

镜像交付方式使用 `--imaging:online|offline`，对应 `.container` 根部及服务段落的 `imaging`；`bootstrap` 仍独立控制引擎依赖。

`.containerized/.settings` 保存基础服务的默认配置。保留已有镜像 tag，Redis、MySQL 和 RustFS 密码引用根 `.env` 的变量。Redis 默认持久存储及 RDB/AOF 双持久化；某次测试可在 plan 清单中改用 `storage=temporary;persistence=none`。共享配置不复制密码值；选用其他服务时仍需填写它们的必填参数。

`otel`、`prometheus` 段落还配置了 `template=.containerized/templates/<服务名>.template`。新建计划或完整制作时输入这两个服务 ID，即自动采用对应的项目模板。模板路径相对于 hosting 源目录，配套 YAML 相对于模板目录。已有清单保留原选择，需要编辑或重新生成才能采用这些默认值；详情见[配置说明](.containerized/README.zh-Hans.md)。

Web 安装包的 Nginx 监听及路由引用来自包根 `.bindings` JSON，三种包格式均以普通文件承载同一文档。经 Nginx 代理的应用绑定默认仅内部访问，其余绑定默认在宿主回环地址同号发布。应用组件可用 `publish!<binding-id-or-alias>=auto|none|transport://IP:port` 覆盖；`none` 不删除代理路由。健康检查默认验证进程存活，可显式配置 JSON `health` 命令。同号 TCP/UDP 分开发布，QUIC 不执行 TCP 探测。未填写端口覆盖时发布所有受支持的监听，包内声明 80 与 8080 时两者都会发布。Nginx 使用 `settings=port=80:18080,443:none`：容器 80 优先映射到宿主 18080，443 仅保留内部监听。已有 `.container` 必须直接采用此语法，Nginx 不接受 `port=127.0.0.1:80`。修改 `.settings` 不会改变已保存的清单。

`plan` 只生成 `name[-tag]@version-architecture.container`，不访问引擎、不解析镜像摘要。缺少必填参数时以紫红色告警并正常保存草稿，make 前补齐。`make` 不重新读取公共 `.settings`，在制作时展开变量；成功后才发布完整清单及 `.tar.gz`，失败保留编辑后的草稿。包内包含中英文 README 和相同完整清单。共享设置可纳入版本管理，生成归档继续忽略。

交互 run 列出 hosting 根目录 `.containerized/*.tar.gz`，末项手工输入路径。Esc 从手工输入退回文件选择，再退回操作菜单。`containerize.cmd run FILE.tar.gz [--engine:podman]` 直接执行，不附加制作选项、不询问版本。工具显示实际本机 Web/TCP 映射及尚未探测局域网可达性的网卡地址；请保留窗口，按 Ctrl+C 删除环境及测试数据。首次准备底图可能联网；Web 请求引擎按所有 IPv4 接口发布，局域网接入还取决于宿主/虚拟机转发和防火墙；Web 探测定向连接实际本机映射，保留 Host/SNI 和证书验证。已验证平台及失败检查方式见制作工具的 run 文档。

制作分支不执行现场安装或服务管理；run 分支在可清理的本机验证容器内安装。健康检查只证明进程/监听存活，不代表业务就绪；部署组合的验收范围见制作工具说明。

容器应用部署选择 `container` 方案，本地 Debug 部署选择 `default`。`.deploy/container/.env` 导入 `.deploy/default/.env`，仅将已配套容器的连接地址覆盖为 `redis`、`mysql`、`rustfs`、`etcd` 服务名，凭据及其他配置继续继承。容器中的 `127.0.0.1` 指向应用自身；本机升迁执行器仍使用 `default` 方案的回环地址，通过基础服务发布端口连接。

### 安装包制作

从 hosting 根目录运行 `deploy.cmd` 并选择源目录、方案、环境、网络、编译配置、平台和架构。Linux 安装验证选择 Release、linux 及匹配架构。失败停止后续流程。

部署成功后，单独运行根目录 `pack.cmd`，选择相同宿主、编译配置、架构、方案、环境和网络，再选择 tar、deb 或 rpm。它只打包已有文件：

```powershell
Set-Location D:/Zongsoft/hosting
.\pack.cmd
```

| 独立 `pack.cmd` 参数 | 默认或行为 |
| --- | --- |
| 格式 | `tar`；也支持 `deb`、`rpm`，三者均设置目标平台为 Linux |
| Edition、版本 | 可留空，按宿主源目录直属 `.edition`（优先）或 `.version` 确定；Edition 与 Debug/Release 编译配置不同 |
| 环境 | 见上文；写入 `Environment`、`DOTNET_ENVIRONMENT`，Web 另有 `ASPNETCORE_ENVIRONMENT` |
| 编译配置 | `Release`；可选 `Debug`，必须对应现有输出 |
| 架构 | `x64`；可选 `arm64`，必须与程序和升迁执行器匹配 |
| 源目录 | 从自动发现的宿主中选择；存在 daemon 时默认选中，否则选中首项。`pack.cmd <source>` 可预选目录 |
| 方案、网络 | default、internal；应与已有部署一致，打包不重新渲染配置 |
| 框架 | 自动读取 hosting 根目录 `.env` 顶层 `framework`，不再询问 |
| 输出目录 | .packages；相对于所选源目录 |
| 升迁输入名称或路径（`--migration`） | 留空跳过；如 `zongsoft`，详见下文 |

| 宿主 | 应用名 / 服务 | 载荷与默认安装目录 |
| --- | --- | --- |
| daemon | `zongsoft.daemon` / `zongsoft.daemon.service` | 展平 `bin/${compilation}/${framework}`；安装到 `/opt/zongsoft/daemon` |
| terminal | `zongsoft.terminal` / 禁用服务 | 展平同样的构建目录；安装到 `/opt/zongsoft/terminal` |
| web/default | `Zongsoft.Hosting.Web` / `zongsoft.web.service` | MIME、配置、wwwroot、plugins 及展平的构建目录；安装到 `/opt/zongsoft/web`，应用监听 `http://*:8069/` |

所有脚本排除 `logs/`；Web 还排除构建目录中的 `*.staticwebassets.*` 和 `plugins/**`，插件载荷统一来自部署后的站点插件目录。Web 显式包含生成的 `web.option` 与 `${application:name}.option`。`:~` 表示把所选目录的内容展平到安装根，不保留原来的 `bin/...` 层级。Web 的服务与 Nginx 配置详见 [Web README](web/README.zh-Hans.md#默认站点打包)。terminal 禁用 systemd 服务，因此 `--daemon-environments` 不会给交互式运行的终端设置进程环境。

输出默认位于所选宿主的 `.packages/`，如 `zongsoft.daemon@1.0.0-x64.deb`；Edition 非空时追加到包名。tar 生成同名 `.tar.gz` 和 `.sh` 安装入口，须配套保留；deb/rpm 各生成一个包文件。打包传入 `--overwrite=true`，同名产物会被覆盖；tar 归档和安装脚本成组替换。

`pack.ps1` 显式传入 `--writeback=true`。制包成功后，源目录存在 `.edition` 时同时回写 `.edition` 和 `.version`（缺失则创建），只有 `.version` 时只更新它，两者均无时成组创建。安装包内始终包含最终身份的 `.version`，不交付源目录直属 `.edition`。安装和升级安装包是另外的操作，脚本不会自动安装。

### 先制作升迁包，再集成安装包

在 hosting 根目录运行 `migrate.cmd`，依次填写升迁名称（默认 `zongsoft`）、可选 Edition、必填版本号/版本文件/目录、平台（默认 `linux`）、架构（默认 `x64`）和方案（默认 `default`）。首次输入路径时留空会使用 `.deploy/${scheme}/migration/${version}/*.migration`；也可连续指定文件，之后留空结束。无目录分隔符的文件名基于该方案和版本目录定位，带目录的相对路径基于 hosting 根目录。裸 `*` 不接受，须用 `*.migration`。

升迁脚本共用 `.shared.ps1` 的交互与执行逻辑：标题加粗青色，字段标签青色，辅助提示灰色；成功、告警、错误分别使用绿、黄、红色的 `[OK]`、`[WARN]`、`[ERROR]` 标记。辅助提示显示在文本输入项下方，并与字段名左侧对齐，光标紧跟字段名和冒号后的空格，按 Enter 进入下一项；连续输入项之间保留一个空行。重定向输出保持纯文本，可设置 `NO_COLOR` 禁用脚本颜色。平台、架构使用同一方向键菜单；文件输入仍接受 `.migration` 路径/通配符，不增加宿主选择。成功后正常结束；交互失败时保留工具诊断、等待按键并返回原始退出码，重定向时不暂停，输入耗尽则取消。

例如在 hosting 根目录制作默认输入的 Linux x64 升迁包：

```powershell
dotnet-migrate --name:zongsoft --version:1.0.0 --platform:linux --architecture:x64 --scheme:default --output:.migration '.deploy/${scheme}/migration/${version}/*.migration'
```

生成 `.migration/zongsoft(migrate)@1.0.0_linux-x64.tar.gz` 与同名 `.sh`。Windows x64 生成对应 `win-x64` 归档与 `.cmd`；Linux 另支持 arm64。制作只解析输入、展开变量并打包，不连接或修改数据库/桶；脚本没有覆盖开关，重新制作同名产物需直接调用工具并明确添加 `--overwrite`。

默认版本目录包含 MySQL 与 Amazon S3 输入，连接参数位于 `.deploy/default/migration/*.ini`。升迁包根部直接包含 `migration.json`、`id`、内部启动入口、原生执行器和依赖，SQL 位于 `.artifacts/mysql/`，不套 `.migration` 目录。

随后在根目录 `pack.cmd` 的升迁提示中填写 `zongsoft`，脚本通过 `--migration` 将此输入传给 `dotnet-pack`。打包器从宿主源目录逐级查找父目录及各层直属 `.migration/`，按最终 Edition、版本和 RID 查找配套文件；两者必须来自同一位置并完整匹配。带目录的输入只定位指定目录，如 daemon 下的 `../.migration/zongsoft` 或 Web 下的 `../../.migration/zongsoft`。该选项不会自动制作升迁包。

安装包把归档和外部启动脚本原样放入安装根 `.migration/`；执行时脚本解压到独立临时目录，计划和执行器直接位于临时目录根部，执行结束后清理。安装时运行 `apply`，状态保存在 `/var/lib/<包名>/packager`，升迁失败阻止服务启动；systemd 启动前运行 `check` 比较本地成功标记。terminal 即使禁用 daemon，也会在安装时执行所集成的升迁。SQL 的重复执行由脚本自身保证幂等。

### 包元数据与依赖

当前 hosting 脚本没有单独的主页、厂家、维护者或依赖提示。可在工具读取的 `.env` 根层定义 `homepage`、`manufacturer`、`maintainer`、`dependencies`，或直接调用 `dotnet-pack` 传入对应选项。主页选项为 `--homepage`；厂家 `--manufacturer` 和维护者 `--maintainer` 默认均为 `Zongsoft`。厂家为 null/空字符串时也使用默认值，纯空白保留。

deb/rpm 的 `--dependencies` 统一采用 `name[:range]`，例如 `--dependencies:"aspnetcore-runtime-11.0:[11.0,12.0)"` 或 `--dependencies:"aspnetcore-runtime-11.0:[11.0)"`。区间外的逗号/分号表示同时依赖，`|` 表示任选一个；打包器分别转换为 Debian `Depends` 和 RPM `Requires`，不自动映射发行版包名。RPM 的替代依赖要求 4.13+，双边范围要求 4.14+。具体规则见 packager 的双语 README。

`upgrade.pack.cmd` / `upgrade.publish.cmd` 使用 `dotnet-upgrade` 制作和发布自动升级产物，与上述 Linux 安装包、升迁包流程独立。

## 容器化

由于一些插件依赖 Redis、RustFS、MySQL、PostgreSQL、Etcd、ClickHouse 或 TDengine，因此本项目同时支持两种基于 _**P**odman/**D**ocker_ 的本地容器化模式。两种模式地位相同，均包含开发宿主和基础服务；Compose 还定义了 ClickHouse 与 TDengine。用户可以根据工具习惯与数据生命周期需求选择。

### 运行模式

模式 | 定义文件 | 管理命令 | 数据生命周期 | 适用场景
-----|----------|----------|--------------|---------
K8s Pod | `zongsoft.pod-*.yaml` | `podman kube play/down` | 停止 Pod 时删除容器数据 | 使用 Kubernetes 清单描述服务，按 Pod 创建和销毁
Podman + Docker Compose | `zongsoft.compose.yaml` | `podman compose` | 可选择保留或清除容器数据 | 使用 Compose 服务模型，按服务或项目管理

两种模式可以安装在同一台机器上，但不要同时用两种模式启动同一个服务，因为它们共享 Windows 宿主端口、`zongsoft-net` 网络以及部分网络别名。

### 共同环境准备

> 建议安装 _**P**odman_ _**CLI**_ 进行容器化处理，下面是它的下载地址：
> - https://podman.io
> - https://github.com/containers/podman/releases

> 💡 如果是 _**W**indows_ 环境，请确保安装了 [_WSL-2_](https://learn.microsoft.com/zh-cn/windows/wsl/install)。

#### Docker Compose Provider（仅 Compose 模式）

选择 K8s Pod 模式时可以跳过本节。选择 Compose 模式时，按下列步骤安装 Docker Compose Provider：

1. 从 https://github.com/docker/compose/releases/download 下载 [**D**ocker-**C**ompose _(Win-X64)_](https://github.com/docker/compose/releases/download/v5.5.0/docker-compose-windows-x86_64.exe) 插件；
2. 将下载的文件更名为 `docker-compose.exe`，并拷贝到 _**P**odman_ 目录中 _（譬如：`C:\Program Files\RedHat\Podman`）_；
3. 创建一个名为 `PODMAN_COMPOSE_PROVIDER` 的环境变量，其值为 `docker-compose.exe` 文件的完整路径 _（譬如：`C:\Program Files\RedHat\Podman\docker-compose.exe`）_；
4. 在终端运行 `podman compose version` 命令进行验证。

#### 网络模式

在 `%USERPROFILE%` 目录中可能存在名为 `.wslconfig` 文件，该文件中可能指定了 _WSL_ 的网络模式，譬如：

```ini
[wsl2]
networkingMode=Mirrored
dnsTunneling=true
firewall=false
autoProxy=true
```

💡 **注意**：这表明 _WSL_ 网络模式为 _镜像_ 模式，这种模式下的多个容器实例之间网络很可能无法互通，即使在 `.wslconfig` 文件中指定了 `hostAddressLoopback=true` 选项，同时在 `.yaml` 容器文件中也指定了 `hostNetwork: true` 参数都不行，更稳妥的方案是采用 `NAT` 网络模式。下面是重置 _WSL_ 网络模式为 `NAT` 模式的操作步骤。

1. 关闭 _WSL_ 虚拟机

```shell
wsl --shutdown
```

2. 删除 `.wslconfig` 文件

	- 方式一：在文件资源管理器地址栏输入：`%USERPROFILE%`，找到并删除 `.wslconfig` 文件。
		> 需要在资源管理器的选项设置中开启显示隐藏文件。

	- 方式二：在宿主机的 _**P**ower**S**hell_ 中执行下列命令进行删除：
		> ```shell
		> rm $env:USERPROFILE\.wslconfig -Force
		> ```

3. 重置网络设置

> 在宿主机的 _**P**ower**S**hell_ 中执行以下命令：<br />
> 注：执行完下面两步后可能需要重启电脑。

```shell
netsh winsock reset
netsh int ip reset
```

4. 检查网络情况

> 重启后，在宿主机的 _**P**ower**S**hell_ 中执行以下命令：

```shell
# 检查 WSL 网络接口状态
wsl ip addr show eth0

# 检查某个端口是否可访问(以6379为例)
wsl ss -tlnp | grep ':6379'
```

> 预期结果：
> - 返回的 `eth0` 网络接口状态应该变为 `UP`
> - 应该能看到 `inet` 地址 _(通常为 `172.x.x.x` 范围)_

#### 目录映射

为方便开发，可以将宿主机中的相关开发目录映射到虚拟机的根目录中，操作步骤：

- 进入虚拟机，编辑 `/etc/fstab` 文件：

	```shell
	sudo vi /etc/fstab
	```

- 在文件末尾追加 _(示例)_：

	```plaintext
	/mnt/d/Automao  /Automao  none bind 0 0
	/mnt/d/Zongsoft /Zongsoft none bind 0 0
	```

- 重启虚拟机

	```shell
	podman machine stop
	podman machine start
	```

#### 镜像配置

容器化工具制作及本机 `run` 使用 `.containerized/.mirrors` 中显式配置的镜像源。例如：

```ini
docker.io=docker.m.daocloud.io
mcr.microsoft.com=mcr.m.daocloud.io
quay.io=quay.m.daocloud.io
```

一个仓库可以配置多个镜像源，以分号分隔，按顺序尝试。工具先复用符合摘要与架构要求的本地缓存，再尝试镜像源，最后尝试原仓库；确定摘要后不会在切换来源时更换镜像。默认制作和 `make` 从最终输出目录读取该文件，`run` 从所选交付包所在目录读取；`plan` 不访问镜像仓库。该文件不写入 `.container` 或交付包，也不会修改 Podman/Docker 的全局配置。不配置时沿用引擎已有行为。镜像源不解决 APT/DNF 软件包源及失效的网络代理问题。

上面的公共镜像源是本目录明确选择的配置，工具不内置或自动启用它们。 `.mirrors` 已补齐 [DaoCloud 官方清单](https://github.com/DaoCloud/public-image-mirror) 的 11 个 Registry；新增项使用上游推荐的 `m.daocloud.io/<源仓库>` 前缀，原有三个别名保留。`k8s.gcr.io` 是旧入口，`registry.ollama.ai` 在上游标为实验性。使用其他镜像源时填写 `主机[:端口][/路径前缀]`，不包含协议、tag、digest 或凭据。

直接运行 Podman、K8s Pod 或 Compose 时，如需全局镜像源，可手工配置 Podman 虚拟机，步骤如下：

1. 进入虚拟机

	```shell
	podman machine ssh
	```

2. 编辑容器注册表文件

	```bash
	sudo vi /etc/containers/registries.conf
	```

	> 编辑该文件内容大致如下：

	```toml
	[[registry]]
	  location = "docker.io"
	[[registry.mirror]]
	  location = "docker.m.daocloud.io"

	[[registry]]
	  location = "mcr.microsoft.com"
	[[registry.mirror]]
	  location = "mcr.m.daocloud.io"

	[[registry]]
	  location = "quay.io"
	[[registry.mirror]]
	  location = "quay.m.daocloud.io"
	```

	每个 `[[registry.mirror]]` 属于它前面的 `[[registry]]`；MCR 必须有独立的 `[[registry]]`，不能作为 Docker Hub 的镜像源。镜像源条目中不填写 `prefix`。

3. 退出并重启虚拟机
	```shell
	podman machine stop
	podman machine start
	```

#### 网络代理

下面以 v2rayN 的 `10808` 混合代理端口为例。请确保 Windows 上的 v2rayN 正在运行，并开启“允许来自局域网的连接”，使 NAT 模式的虚拟机能够访问宿主机代理。如果 `/etc/environment` 或 `/etc/profile.d/proxy.sh` 已有旧代理配置，也应同步更新端口；HTTP 和 HTTPS 的代理地址均可使用 `http://<Windows宿主地址>:10808`。

1. 进入虚拟机

	```shell
	podman machine ssh
	```

2. 在容器虚拟机内运行下面命令：

	> - 创建一个设置网络代理环境变量的脚本文件；
	> - 创建一个 systemd 后台服务，使其在容器启动时运行上面的脚本；

```bash
cat > /usr/local/bin/set-podman-proxy-env.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

WIN_HOST="$(ip route | awk '/default/ {print $3; exit}')"
PROXY="socks5h://${WIN_HOST}:10808"
NO_PROXY_VALUE="localhost,127.0.0.1,::1"

systemctl set-environment \
	HTTP_PROXY="${PROXY}" \
	HTTPS_PROXY="${PROXY}" \
	ALL_PROXY="${PROXY}" \
	http_proxy="${PROXY}" \
	https_proxy="${PROXY}" \
	all_proxy="${PROXY}" \
	NO_PROXY="${NO_PROXY_VALUE}" \
	no_proxy="${NO_PROXY_VALUE}"
EOF

chmod +x /usr/local/bin/set-podman-proxy-env.sh

cat > /etc/systemd/system/podman-proxy-env.service <<'EOF'
[Unit]
Description=Set dynamic Windows proxy environment for Podman machine
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/set-podman-proxy-env.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now podman-proxy-env.service
```


### 数据库初始化前置条件

两种模式都会在首次创建 MySQL 或 PostgreSQL 容器时运行初始化 SQL。请确保 [hosting](https://github.com/Zongsoft/hosting) 的同级目录中存在下列仓库：

- [administratives](https://github.com/Zongsoft/administratives)
- [discussions](https://github.com/Zongsoft/discussions)
- [framework](https://github.com/Zongsoft/framework)

如果这些仓库或 SQL 文件缺失，数据库容器将无法按预期完成初始化。

### K8s Pod 模式

该模式使用 Kubernetes Pod YAML 描述服务，通过 Podman 的 `kube play` 和 `kube down` 命令管理 Pod，只需要 Podman CLI。

#### Pod 文件

- [zongsoft.pod-host.yaml](./zongsoft.pod-host.yaml)：包含 .NET SDK 11、`systemd` 和 `nginx` 等工具的开发宿主容器。
	> 该文件包含网络代理配置，应根据本机环境调整。
- [zongsoft.pod-etcd.yaml](./zongsoft.pod-etcd.yaml)：Etcd 分布式配置容器。
- [zongsoft.pod-redis.yaml](./zongsoft.pod-redis.yaml)：Redis 分布式缓存容器。
- [zongsoft.pod-rustfs.yaml](./zongsoft.pod-rustfs.yaml)：RustFS 分布式文件系统容器。
- [zongsoft.pod-mysql.yaml](./zongsoft.pod-mysql.yaml)：MySQL 数据库容器及初始化脚本。
- [zongsoft.pod-postgres.yaml](./zongsoft.pod-postgres.yaml)：PostgreSQL 数据库容器及初始化脚本。

#### 启动 Pod

在文件资源管理器中双击 `zongsoft.pod(start).cmd`，或者在命令提示符中运行：

```cmd
zongsoft.pod(start).cmd
```

根据提示输入需要启动的 Pod：

- `host`：开发宿主容器；
- `etcd`：Etcd；
- `redis`：Redis；
- `rustfs`：RustFS；
- `mysql`：MySQL；
- `postgres`、`postgre` 或 `postgresql`：PostgreSQL；
- `exit`：退出脚本。

脚本会确保 `zongsoft-net` 网络存在，再通过 `podman kube play --network zongsoft-net --replace` 创建或替换指定 Pod。

使用下列命令查看 Pod 和容器状态：

```shell
podman ps --all --pod
```

#### 停止 Pod

在文件资源管理器中双击 `zongsoft.pod(stop).cmd`，或者在命令提示符中运行：

```cmd
zongsoft.pod(stop).cmd
```

根据提示输入要停止的 Pod。输入单个名称时，脚本通过 `podman kube down` 停止并删除该 Pod。

> ⚠️ 输入 `*` 会执行 `podman stop -a` 和 `podman rm -afv`，影响当前 Podman 环境中的所有容器，而不仅是本项目。使用前应确认没有其他需要保留的容器。

`kube down` 会删除 Pod 和容器，容器可写层中的数据不会保留；RustFS 的 `.attachments` 宿主机绑定目录和数据库初始化 SQL 源文件不会因此删除。

#### Pod 网络地址

所有 Pod 都加入 `zongsoft-net`。容器访问另一个 Pod 时使用 Pod 名和容器端口：

Pod 名 | 容器名 | Pod 内地址 | Windows 地址
-------|--------|------------|-------------
`zongsoft` | `zongsoft-host` | `zongsoft` | _未映射端口_
`zongsoft.distributed` | `zongsoft.distributed-etcd` | `zongsoft.distributed:2379` | `localhost:2379`
`zongsoft.caching` | `zongsoft.caching-redis` | `zongsoft.caching:6379` | `localhost:6379`
`zongsoft.data` | `zongsoft.data-mysql` | `zongsoft.data:3306` | `localhost:3306`
`zongsoft.data` | `zongsoft.data-postgres` | `zongsoft.data:5432` | `localhost:5432`
`zongsoft.io` | `zongsoft.io-rustfs` | `zongsoft.io:9000` | `localhost:9000`、`localhost:9001`

MySQL 与 PostgreSQL 使用相同的 Pod 名 `zongsoft.data`，因此该模式下应根据需要选择其中一种数据库，不要同时启动两者。

例如，从开发宿主容器访问 RustFS 和 Redis：

```shell
podman exec --interactive --tty zongsoft-host bash
curl -L -A "Mozilla/5.0(Linux; x64)" http://zongsoft.io:9001
redis-cli -h zongsoft.caching -p 6379
zongsoft.caching:6379> auth xxxxxx
OK
```

#### Pod 常用命令

```shell
# 查看日志
podman logs zongsoft-host
podman logs zongsoft.data-mysql
podman logs zongsoft.data-postgres
podman logs zongsoft.caching-redis

# 进入容器
podman exec --interactive --tty zongsoft-host bash
podman exec --interactive --tty zongsoft.data-mysql bash
podman exec --interactive --tty zongsoft.data-postgres bash
podman exec --interactive --tty zongsoft.caching-redis bash

# 不使用脚本，直接启动 Pod
podman network exists zongsoft-net || podman network create zongsoft-net
podman kube play --network zongsoft-net --replace .\zongsoft.pod-redis.yaml
podman kube play --network zongsoft-net --replace .\zongsoft.pod-mysql.yaml
podman kube play --network zongsoft-net --replace .\zongsoft.pod-postgres.yaml

# 不使用脚本，直接停止并删除 Pod
podman kube down .\zongsoft.pod-host.yaml
podman kube down .\zongsoft.pod-redis.yaml
podman kube down .\zongsoft.pod-mysql.yaml
podman kube down .\zongsoft.pod-postgres.yaml

# 下列命令影响当前 Podman 环境的全部容器，使用前务必确认范围
podman stop -a
podman rm -afv

# 删除本地 RustFS 镜像
podman rmi rustfs:latest
```

### Podman + Docker Compose 模式

该模式使用 [zongsoft.compose.yaml](./zongsoft.compose.yaml) 统一描述服务，通过 `podman compose` 调用 Docker Compose Provider，支持按服务启停、选择数据保留策略和进行项目级管理。

#### Compose 服务

服务名 | 用途
-------|-----
`host` | 包含 .NET SDK 11、`systemd` 和 `nginx` 等工具的开发宿主容器
`etcd` | Etcd 分布式配置服务
`redis` | Redis 分布式缓存服务
`mysql` | MySQL 数据库及初始化脚本
`postgres` | PostgreSQL 数据库及初始化脚本
`clickhouse` | ClickHouse 分析数据库，初始化 `zongsoft` 数据库及 `program` 账号
`tdengine` | TDengine 时序数据库
`rustfs` | RustFS 分布式文件系统

Compose 容器名称由 Compose 生成，日常操作应使用稳定的服务名，不要依赖具体容器名。

#### 启动 Compose 服务

在文件资源管理器中双击 `zongsoft.compose(start).cmd`，或者直接传入服务名：

```cmd
zongsoft.compose(start).cmd redis
zongsoft.compose(start).cmd mysql
zongsoft.compose(start).cmd clickhouse
zongsoft.compose(start).cmd tdengine
zongsoft.compose(start).cmd "*"
```

支持 `host`、`etcd`、`redis`、`mysql`、`postgres`、`clickhouse`、`tdengine`、`rustfs` 和 `*`；其中 `*` 表示启动 `zongsoft.compose.yaml` 中的全部服务。

启动脚本会依次检查 Podman、Docker Compose Provider 和 Podman machine，并幂等创建外部共享网络 `zongsoft-net`。

使用下列命令查看本项目服务状态：

```shell
podman compose --file zongsoft.compose.yaml --project-name zongsoft ps --all
```

#### 停止 Compose 服务

停止脚本提供保留数据和清除数据两种模式。

```cmd
# 默认行为：停止容器并保留容器可写层和匿名卷
zongsoft.compose(stop).cmd mysql
zongsoft.compose(stop).cmd mysql --keep

# 停止并删除容器及匿名卷，清除容器内数据
zongsoft.compose(stop).cmd mysql --clean

# 清除本项目的全部 Compose 容器及匿名卷
zongsoft.compose(stop).cmd "*" --clean
```

双击脚本交互运行时，脚本会询问是否删除容器并清除数据。

- `--keep` 使用 `podman compose stop`，再次启动时继续使用原容器数据；
- `--clean` 对单个服务使用 `podman compose rm --stop --force --volumes`；
- `* --clean` 使用 `podman compose down --remove-orphans --volumes`；
- 两种模式都不会删除外部共享网络 `zongsoft-net`；
- `--clean` 不会删除 RustFS 的 `.attachments` 绑定目录或数据库初始化 SQL 源文件。

#### Compose 网络地址

所有 Compose 服务都加入 `zongsoft-net`，可以通过服务名或网络别名互相访问：

服务 | 容器内地址 | Windows 地址
-----|------------|-------------
`host` | `host` 或 `zongsoft` | _未映射端口_
`etcd` | `etcd:2379` 或 `zongsoft.distributed:2379` | `localhost:2379`
`redis` | `redis:6379` 或 `zongsoft.caching:6379` | `localhost:6379`
`mysql` | `mysql:3306` 或 `zongsoft.data.mysql:3306` | `localhost:3306`
`postgres` | `postgres:5432` 或 `zongsoft.data.postgres:5432` | `localhost:5432`
`clickhouse` | `clickhouse:8123` 或 `zongsoft.data.clickhouse:8123` | `localhost:8123`
`tdengine` | `tdengine:6030`/`tdengine:6041` 或 `zongsoft.data.tdengine` | `localhost:6030`、`localhost:6041`
`rustfs` | `rustfs:9000` 或 `zongsoft.io:9000` | `localhost:9000`、`localhost:9001`

MySQL 与 PostgreSQL 在该模式下使用不同的服务名和网络别名，可以同时启动。

ClickHouse 首次初始化会创建 `zongsoft` 数据库和 `program` 账号；应用数据表需另行创建。TDengine 默认使用 `root` 账号，不会自动创建 `web/default/Zongsoft.Hosting.Web.option` 配置的 `zongsoft` 数据库及 `program` 账号；使用该连接前应先建库、建账号。Zongsoft TDengine 驱动使用 6041 端口的 WebSocket 接口，宿主应配置此端点。

容器访问 Windows 宿主机时使用 `host.containers.internal`。例如 Windows 服务监听 `8080` 端口，容器内使用：

```text
http://host.containers.internal:8080
```

`host` 服务默认直连网络；需要网络代理时可设置 `ZONGSOFT_HTTP_PROXY` 和 `ZONGSOFT_HTTPS_PROXY` 环境变量。

#### Compose 常用命令

```shell
# 查看日志
podman compose --file zongsoft.compose.yaml --project-name zongsoft logs host
podman compose --file zongsoft.compose.yaml --project-name zongsoft logs mysql
podman compose --file zongsoft.compose.yaml --project-name zongsoft logs postgres
podman compose --file zongsoft.compose.yaml --project-name zongsoft logs clickhouse
podman compose --file zongsoft.compose.yaml --project-name zongsoft logs tdengine
podman compose --file zongsoft.compose.yaml --project-name zongsoft logs redis

# 进入容器
podman compose --file zongsoft.compose.yaml --project-name zongsoft exec host bash
podman compose --file zongsoft.compose.yaml --project-name zongsoft exec mysql bash
podman compose --file zongsoft.compose.yaml --project-name zongsoft exec postgres bash
podman compose --file zongsoft.compose.yaml --project-name zongsoft exec redis bash

# 直接启动指定服务
podman network exists zongsoft-net || podman network create zongsoft-net
podman compose --file zongsoft.compose.yaml --project-name zongsoft up --detach redis
podman compose --file zongsoft.compose.yaml --project-name zongsoft up --detach mysql
podman compose --file zongsoft.compose.yaml --project-name zongsoft up --detach postgres
podman compose --file zongsoft.compose.yaml --project-name zongsoft up --detach clickhouse
podman compose --file zongsoft.compose.yaml --project-name zongsoft up --detach tdengine

# 停止服务但保留数据
podman compose --file zongsoft.compose.yaml --project-name zongsoft stop redis mysql postgres

# 删除本项目容器但保留匿名卷和共享网络
podman compose --file zongsoft.compose.yaml --project-name zongsoft down

# 删除本项目容器及匿名卷，保留共享网络
podman compose --file zongsoft.compose.yaml --project-name zongsoft down --volumes
```

### 两种模式的共同说明

#### 在两种模式之间切换

两种模式共享 `zongsoft-net`、Windows 宿主端口和部分网络别名。不要同时用两种模式启动同一个服务，否则会发生端口或网络名称冲突。

切换模式前，应先用当前模式对应的停止脚本关闭相关服务：

- 从 K8s Pod 切换到 Compose：运行 `zongsoft.pod(stop).cmd` 停止对应 Pod；
- 从 Compose 切换到 K8s Pod：运行 `zongsoft.compose(stop).cmd <service> --clean` 删除对应 Compose 容器。

#### Windows 与容器通讯

- Windows 访问基础服务：使用 `localhost` 和对应的映射端口；
- 容器访问 Windows：使用 `host.containers.internal`；
- 容器相互访问：使用当前模式文档中列出的 Pod 名、服务名或网络别名；
- 不要在配置中固定容器 IP，因为容器重新创建后 IP 可能变化。

#### 启动就绪时间

- `host` 容器首次启动时需要安装并初始化 `systemd`、`nginx` 等工具，容器显示运行后仍可能需要等待；
- MySQL 和 PostgreSQL 首次启动时需要执行建表及数据初始化 SQL，应等待初始化完成后再连接；
- 可以通过当前模式对应的日志命令确认初始化进度。

#### 默认开发凭据

服务 | 用户名或访问键 | 密码或密钥
-----|----------------|-----------
Redis | _无用户名_ | `xxxxxx`
MySQL | `program` | `xxxxxx`
MySQL | `root` | `xxxxxx`
PostgreSQL | `program` | `xxxxxx`
ClickHouse | `program` | `xxxxxx`
TDengine | `root` | `taosdata`
RustFS | `rustfsadmin` | `rustfsadmin`

这些凭据仅用于本地开发。Compose 模式可以通过 `ZONGSOFT_REDIS_PASSWORD`、`ZONGSOFT_MYSQL_PASSWORD`、`ZONGSOFT_MYSQL_ROOT_PASSWORD`、`ZONGSOFT_POSTGRES_PASSWORD`、`ZONGSOFT_CLICKHOUSE_PASSWORD`、`ZONGSOFT_TDENGINE_ROOT_PASSWORD`、`ZONGSOFT_RUSTFS_ACCESS_KEY` 和 `ZONGSOFT_RUSTFS_SECRET_KEY` 环境变量覆盖默认值。
安装升迁包时，应确保 MySQL root 密码与 `.env` 中的 `[mysql] root_password` 一致。

## 许可

本项目采用 [MIT](LICENSE) 许可协议。第三方内容保留各自的版权和许可声明。
