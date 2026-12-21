---
name: zongsoft-hosting-maintenance
description: 维护 Hosting 的宿主引用、共享程序集和插件部署清单，验证事务相关包在终端、守护进程和 Web 宿主中的配套关系。
---

# 宿主依赖检查

1. 阅读 [仓库约定](AGENTS.md) 与目标宿主的就近规则。核对 [构建属性](Directory.Build.props) 中的框架路径与引用开关，以及 [包版本](Directory.Packages.props) 中的 Core、Web、Plugins 和 Plugins.Web。
2. 核对 [共享部署清单](packages) 的 Data 和驱动版本，以及 [Web 部署清单](web/web.deploy) 中两个 Discussions 包的版本。宿主提供四个共享基础库，插件部署清单不重复复制。版本组合见 [兼容性说明](README.zh-Hans.md#框架兼容性)。
3. 在干净的工作区使用下列命令验证 NuGet 引用。验证依赖下限时，将 `NUGET_PACKAGES` 指向独立的空目录。对照每个宿主的 `obj/project.assets.json`、`.deps.json` 和输出目录，核对实际解析的包版本和程序集。使用相邻源码时，先生成匹配的本地输出。

```powershell
dotnet build terminal/Zongsoft.Hosting.Terminal.csproj -c Release -p:ZongsoftFrameworkPathReferenced=false
dotnet build daemon/Zongsoft.Hosting.Daemon.csproj -c Release -p:ZongsoftFrameworkPathReferenced=false
dotnet build web/default/Zongsoft.Hosting.Web.csproj -c Release -p:ZongsoftFrameworkPathReferenced=false
```

若首次事务调用报找不到成员，先核实进程实际装载的路径、版本与包内文件哈希。区分宿主构建输出、插件副本和同版本的本地缓存。部署、安装和服务启停按仓库授权边界另行处理。
