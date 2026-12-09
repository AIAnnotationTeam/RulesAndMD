# KMP 项目的常用第三方库

## 外部平台能力选型（强制）

外部平台能力遵守 [统一选型规则](平台能力选择原则.md#外部平台能力选型强制)，优先从 [Cloudflare 能力清单](../平台能力/Cloudflare能力清单.md) 和 [百炼平台能力清单](../平台能力/百炼平台能力清单.md) 选择。本文的固定技术栈约束客户端工程，不代表固定绑定云服务商；平台优先级、适用性验证和例外条件统一以该规则为准；用户明确指定、项目约束或清单能力不足等情况，须在方案中记录采用依据。方案须确定实际采用的服务与 SDK，并与对应架构、库清单同步。

客户端通用接入边界见 [统一接入规则](平台能力选择原则.md#客户端接入边界)。沿用 Ktor，在共享 Data 层接入项目 API；原生推送、支付与安全存储通过各 Platform Source Set 适配，逐端验证 Android、iOS 与 Desktop 支持情况。

服务端云 SDK 不因本清单而加入客户端依赖。沿用下文网络库，经 Repository / Data Adapter 调用所选平台的项目 API；仅在直传、实时媒体等已验证场景使用短期受限凭证。模型、支付和云管理长期密钥留在服务端。

本清单面向 macOS、iOS／iPadOS、Android 与 Windows 的 Kotlin Multiplatform 项目，与 [KMP 架构规范](kmp-架构.md) 保持一致。共享业务使用 Koin、Ktor、Room KMP 与 Gradle 多模块；Apple 使用 SwiftUI，Compose 及其导航、图片与生命周期集成仅进入 Android／Windows UI 模块与对应宿主，不导出到 Apple Framework。清单表示可选依赖及用途，不要求一次性安装全部库或提前构建全部平台；具体目标、版本和验证状态在项目唯一版本目录与进度中维护。

# Kotlin 基础与并发工具

| 第三方库 | 简要介绍 |
| --- | --- |
| `kotlinx-coroutines-core` | Kotlin 官方协程库，用于跨端异步任务、并发控制、`Flow` 与 `StateFlow` 状态流，是 ViewModel、Use Case 和数据层的基础。 |
| `org.jetbrains.kotlinx:kotlinx-coroutines-swing` | 为 Windows Compose Desktop 的 ViewModel 提供 Main Dispatcher；仅配置在 Windows UI 的 desktopMain 或宿主 JVM 运行时，不进入非 UI 共享业务、Android 或 Apple Framework。若运行时已由依赖图提供，确认后无需重复声明，版本与 coroutines-core 对齐。 |
| `kotlinx-serialization-json` | Kotlin 官方序列化库，用于 API JSON 编解码、持久化对象序列化和类型安全路由参数。 |
| `kotlinx-datetime` | Kotlin 官方跨平台日期时间库，用于处理时区、日期、时间与时间戳，避免在共享层依赖 Java 或 Apple 平台日期 API。 |
| `kotlinx-collections-immutable` | Kotlin 官方不可变集合库，用于 `UiState`、领域模型和状态流，避免可变集合导致界面状态被意外修改。 |
| `kotlinx-atomicfu` | Kotlin 官方原子操作库，用于跨平台并发场景中的轻量原子读写和状态控制。 |

# 网络通信工具

| 第三方库 | 简要介绍 |
| --- | --- |
| `io.ktor:ktor-client-core` | Ktor 跨平台 HTTP 客户端核心，用于 REST API 请求、请求管线、超时、重试与统一错误处理。 |
| `io.ktor:ktor-client-content-negotiation` | Ktor 内容协商插件，与 `kotlinx-serialization-json` 结合，实现 HTTP 请求和响应的 JSON 自动编解码。 |
| `io.ktor:ktor-client-logging` | Ktor 请求日志插件，用于开发和排障阶段记录 URL、状态码、耗时与请求错误。 |
| `io.ktor:ktor-client-websockets` | Ktor WebSocket 客户端，用于 IM、实时通知、协作编辑和 AI 流式事件等双向通信场景。 |
| `io.ktor:ktor-client-okhttp` | Android 平台 Ktor 引擎，基于 OkHttp 执行 HTTP 与 WebSocket 请求。 |
| `io.ktor:ktor-client-darwin` | macOS／iOS 平台 Ktor 引擎，基于 Darwin 网络栈执行 HTTP 与 WebSocket 请求。 |
| `io.ktor:ktor-client-cio` | Windows JVM Desktop 平台 Ktor 引擎，用于桌面端 HTTP 与 WebSocket 请求。 |

# 依赖注入工具

| 第三方库 | 简要介绍 |
| --- | --- |
| `io.insert-koin:koin-core` | Koin 跨平台依赖注入核心，用于注册 Core Module、Feature Module、Repository、Use Case 与 ViewModel。 |
| `io.insert-koin:koin-compose` | Koin 与 Compose Multiplatform 集成库，仅用于 Android／Windows Compose UI 的依赖获取；展示 ViewModel 按选定版本所需集成配置，不进入共享业务 DI。 |
| `io.insert-koin:koin-test` | Koin 测试库，用于校验 Module 定义、依赖图和注入实例。 |

# 本地存储工具

| 第三方库 | 简要介绍 |
| --- | --- |
| `androidx.room:room-runtime`（Room KMP） | AndroidX 跨平台关系型数据库框架，用于实体建模、DAO 查询、Migration 和离线缓存；共享层定义数据库模型与 DAO。 |
| `androidx.room:room-compiler` | Room KSP 代码生成器，用于生成类型安全的数据库访问实现。 |
| `androidx.sqlite:sqlite-bundled` | 独立的跨平台 SQLite Driver，用于已验证的 Apple／Windows 等目标；版本与 Room 分别声明。 |
| `androidx.datastore:datastore-preferences`（DataStore KMP） | AndroidX 跨平台键值存储库，用于应用偏好、功能开关、引导状态和非敏感轻量配置。 |
| `com.squareup.okio:okio` | Square 跨平台 I/O 库，用于文件读写、流处理、二进制数据和文件系统抽象。 |

# 界面布局与图片工具

| 第三方库 | 简要介绍 |
| --- | --- |
| `org.jetbrains.compose`（Compose Multiplatform） | JetBrains 跨平台声明式 UI 框架，本模板用于共享 Android／Windows 的界面、主题和资源；org.jetbrains.compose 是 Gradle 插件 ID，具体库依赖按用途声明。 |
| `org.jetbrains.androidx.navigation:navigation-compose` | 仅用于 Android／Windows Compose UI 的导航库，Apple 使用 SwiftUI 导航；用于类型安全路由、嵌套导航图、返回栈和 Deep Link。 |
| `org.jetbrains.androidx.lifecycle:lifecycle-viewmodel-compose` | Kotlin Multiplatform ViewModel 与 Compose 集成库，仅在 Compose UI 层管理生命周期绑定的展示 ViewModel 与界面状态，不用于承载应用级业务任务。 |
| `io.coil-kt.coil3:coil-compose` | Coil 3 跨平台图片加载库，支持 Android、iOS 和 JVM；本模板仅在 Android／Windows Compose UI 使用异步加载、缓存与 AsyncImage，Apple 图片展示使用 SwiftUI 本端能力。 |

# 动画与交互组件

| 第三方库 | 简要介绍 |
| --- | --- |
| `io.github.alexzhirkevich:compottie` | Compose Multiplatform 的 Lottie 动画播放器，用于引导页、加载状态、空状态和业务反馈动画。 |

# 监控与性能工具

| 第三方库 | 简要介绍 |
| --- | --- |
| `co.touchlab:kermit` | Touchlab 的跨平台日志库，用于统一 macOS、iOS、Android 与 Windows 的分级日志、Tag 和平台日志输出。 |

# 开发与代码检查工具

| 第三方库 | 简要介绍 |
| --- | --- |
| `io.gitlab.arturbosch.detekt` | Kotlin 静态分析工具，用于检查复杂度、潜在缺陷、重复代码和团队代码规范。 |
| `com.autonomousapps.dependency-analysis` | Gradle 依赖分析插件，用于识别未使用、错误暴露和冗余的模块或三方依赖，维护多模块依赖边界。 |
| `com.google.devtools.ksp` | Kotlin Symbol Processing 代码生成工具，用于 Room 等处理器生成代码；Koin Core DSL 不因此强制接入 KSP，仅实际采用相应代码生成方案时配置处理器。 |

# 自动化测试工具

| 第三方库 | 简要介绍 |
| --- | --- |
| `kotlin-test` | Kotlin 官方跨平台测试框架，用于 `commonTest` 中的断言、测试组织和跨端单元测试。 |
| `kotlinx-coroutines-test` | Kotlin 官方协程测试库，用于控制测试调度器、虚拟时间和 `Flow` 行为，验证 ViewModel 与 Use Case。 |
| `app.cash.turbine:turbine` | Cash App 的 Flow 测试库，用于断言 `StateFlow`、`SharedFlow` 的发射顺序、完成和异常。 |
| `org.jetbrains.compose.ui:ui-test` | 仅用于 Compose UI 模块的测试，验证 Android／Windows Screen 语义节点、用户交互、加载态、空态和错误态。 |

SQLite Driver 坐标参考：[Room KMP 官方配置](https://developer.android.com/kotlin/multiplatform/room)。Room 运行时与编译器使用同一选定系列，不混用 androidx.room 与 androidx.room3 坐标；本清单不授权升级到预览版。

Compose ViewModel 坐标与桌面 Main Dispatcher 配置参考：[Kotlin Multiplatform ViewModel](https://kotlinlang.org/docs/multiplatform/compose-viewmodel.html)。具体版本随项目当前目标验证，不直接照搬文档示例版本。
