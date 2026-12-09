# Kotlin Multiplatform 中大型项目架构规范

## 外部平台能力选型（强制）

外部平台能力遵守 [统一选型规则](平台能力选择原则.md#外部平台能力选型强制)，优先从 [Cloudflare 能力清单](../平台能力/Cloudflare能力清单.md) 和 [百炼平台能力清单](../平台能力/百炼平台能力清单.md) 选择。本文的固定技术栈约束客户端工程，不代表固定绑定云服务商；平台优先级、适用性验证和例外条件统一以该规则为准；用户明确指定、项目约束或清单能力不足等情况，须在方案中记录采用依据。方案须确定实际采用的服务与 SDK，并与对应架构、库清单同步。

客户端通用接入边界见 [统一接入规则](平台能力选择原则.md#客户端接入边界)。沿用 Ktor，在共享 Data 层接入项目 API；原生推送、支付与安全存储通过各 Platform Source Set 适配，逐端验证 Android、iOS 与 Desktop 支持情况。

## 第三方配置管理（强制）

可公开的第三方服务地址、应用 ID、客户端公开标识等项目配置统一定义在 `core/common/src/commonMain/kotlin/com/company/core/common/config/AppEnvironment.kt` 的 `AppEnvironment` 中，其他代码统一引用，禁止分散定义；本工程不强制使用环境文件。 Cloudflare 管理令牌、百炼长期 API Key、支付私钥和数据库管理凭据仅保存在可信服务端，禁止放进 AppEnvironment 或打包到客户端。用户自有 Provider API Key 与上述应用密钥区分：由用户填写，经 expect/actual 平台能力保存到本机安全存储；用户会话与受限短期凭证同样按平台安全存储规范管理，不写入 AppEnvironment、普通设置或日志，不因凭据保存新增后台代理。

本规范覆盖 macOS、iOS／iPadOS、Android 与 Windows。Apple 页面使用 SwiftUI 与必要 AppKit／UIKit 互操作，Android／Windows 页面使用 Compose Multiplatform，Compose 组导航使用 Navigation Compose Multiplatform。KMP 共享非 UI 业务，Koin 管理共享依赖、Ktor Client 访问网络、Room KMP 管理本地数据库、StateFlow 输出共享状态，使用 Gradle 多模块组织 Kotlin 源码。Windows 使用 JVM Desktop；Mac 使用 Kotlin/Native 非 UI Framework，不使用 JVM Desktop UI。

采用**按业务域模块化 + Feature 内 MVVM 与 Clean Architecture**。业务模块是代码归属的第一边界；展示、用例、领域模型与数据实现是业务域内部的第二边界；展示层按 UI 框架放置，业务归属不变，不要求展示与业务处于同一 Gradle 模块。系统能力差异通过 Kotlin Source Set 的 expect/actual 封装；SwiftUI／Compose 展示差异留在对应 UI 工程，不向业务代码扩散。

## 0.1 默认第三方库基线

| 能力 | 默认库 | 固定归属 |
| --- | --- | --- |
| 并发与序列化 | `kotlinx-coroutines`、`kotlinx-serialization-json`、`kotlinx-datetime` | `core:common`，Domain 和 Use Case 使用跨平台 API |
| Compose 展示生命周期 | `org.jetbrains.androidx.lifecycle:lifecycle-viewmodel-compose`；Windows 使用 `org.jetbrains.kotlinx:kotlinx-coroutines-swing` 提供 Main Dispatcher | ViewModel 集成仅进入 composeApp 的 UI 层；Swing 仅配置在 Windows UI 的 desktopMain／宿主 JVM 依赖，确认运行时已有同一实现时不重复声明，不进入非 UI 业务或 Apple Framework |
| 网络 | Ktor Client Core、Content Negotiation、WebSockets；Android 使用 OkHttp 引擎，macOS／iOS 使用 Darwin 引擎，Windows JVM Desktop 使用 CIO 引擎 | `core:network` |
| 依赖注入 | Koin Core；Compose 组按需使用 Koin Compose | 各非 UI 模块的 `di`、`sharedApp` 业务聚合；Compose 集成仅在 `composeApp` |
| UI 与导航 | Apple SwiftUI；Android／Windows Compose Multiplatform 与 Navigation Compose | Apple 宿主、`composeApp` 及对应 Android／Windows 宿主；共享业务不依赖 UI |
| 本地数据 | Room KMP、Bundled SQLite Driver、DataStore | 数据库、DAO、Entity 在所属 Feature 或运行模块；`core:database` 提供驱动、路径及迁移基础，`core:datastore` 保存偏好 |
| 图片与日志 | Compose 组按需使用 Coil 3 Compose；共享日志使用 Kermit | `composeApp`、`core:logging`；Apple 图片展示留在 SwiftUI 宿主 |
| 代码生成与依赖检查 | KSP、Detekt、Dependency Analysis Gradle Plugin | 根 Gradle 构建和 CI |
| 测试 | Kotlin Test、Coroutines Test、Turbine；两类 UI 分别验证 | 非 UI `commonTest`、平台测试、`composeApp` UI 测试与 SwiftUI 宿主验证 |

### 0.2 按功能启用的预置库

| 功能 | 库 | 固定要求 |
| --- | --- | --- |
| 动画 | Compottie | 只在存在 Lottie 动画时启用，封装在 Compose UI 的 Design System，Apple 按本端 UI 实现 |
| 崩溃与性能 | Sentry Kotlin Multiplatform | 统一放 `core:logging`，业务模块不直接初始化 SDK |
| 推送 | Firebase Messaging 或平台推送 SDK | 仅对应平台和渠道启用，通过 Platform Source Set 封装 |
| 支付 | RevenueCat 或平台支付 SDK | 仅项目已授权且后台协议与渠道支持时启用，Domain 只依赖支付协议；不因模板新增支付后台 |

## 1. 架构层级

| 层级 | 模块／工程 | 职责 | 允许依赖 | 禁止依赖 |
| --- | --- | --- | --- | --- |
| Application | `macosApp`、`iosApp` 原生工程；`:androidApp`、`:desktopApp`、`:composeApp`、`:sharedApp` | 各端启动、UI 根与导航；sharedApp 提供非 UI 门面、业务聚合与 DI | UI 调用 sharedApp 公开门面；sharedApp 依赖 `feature:*`、非 UI `core:*` | 被 Feature 或 Core 反向依赖；共享业务依赖 UI |
| Feature | `:feature:<feature>` | 业务域的用例、领域规则与 Repository 实现；对应展示按同一业务域在 UI 工程内组织 | 自身、非 UI `core:*` | UI 框架、其他 Feature 内部实现、Application |
| Core | `:core:*` | 跨 Feature 复用的非 UI 网络、数据库基础、模型、平台适配与设计 Token | 更基础的 Core 模块 | Application、Feature |
| Platform | 能力所属模块的 `macosMain`、`iosMain`、`androidMain`、`desktopMain` | Mac、iPhone／iPad、Android 与 Windows 专属 API、actual 实现、平台 SDK 初始化 | 当前模块的 `commonMain` 与平台依赖 | 其他 Feature 的内部实现 |

| Feature 内层 | 目录 | 职责 |
| --- | --- | --- |
| Presentation | Compose：`composeApp/.../feature/<feature>/presentation`；SwiftUI：Apple 宿主对应业务目录 | 页面、组件、展示对象与状态；业务归属仍为该 Feature，调用 sharedApp 门面，不进入共享业务模块 |
| Domain | `domain` | 实体、值对象、Repository 接口、Use Case、纯业务规则 |
| Data | `data` | Ktor API、Room DAO、DTO、Entity、Mapper、Repository 实现 |
| DI | `di` | Feature 的 Koin Module；组装本 Feature 内部依赖 |

## 2. 根目录与模块结构

```text
project/
├── macosApp/                                    # Mac SwiftUI 工程，调用 KMP 非 UI Framework
├── androidApp/                                  # Android 启动工程与 Manifest
│   └── src/main/kotlin/.../MainActivity.kt
├── iosApp/                                      # iPhone／iPad SwiftUI 工程与 Swift 入口
│   └── iosApp/
│       └── iOSApp.swift
├── desktopApp/                                  # Windows Compose Desktop JVM 启动与打包模块
│   └── src/main/kotlin/.../Main.kt
├── sharedApp/                                   # 非 UI 门面、跨业务组装与 Koin 聚合
│   └── src/                                     # commonMain 与当前平台 Source Set；Apple 输出 Framework
├── composeApp/                                  # Android／Windows 共享展示与导航
│   └── src/
│       ├── commonMain/kotlin/com/company/app/
│       │   ├── App.kt                           # 根 Compose UI
│       │   ├── di/UiModule.kt                   # 仅 Compose 展示依赖
│       │   ├── feature/<feature>/presentation/  # 对应业务页面、组件、ViewModel 与 UiState
│       │   ├── designsystem/                   # Compose Theme、控件与图片展示
│       │   ├── navigation/
│       │   │   ├── AppNavHost.kt                # Compose 组根导航图
│       │   │   ├── Routes.kt                    # 类型安全路由定义
│       │   │   └── NavExtensions.kt
│       │   └── startup/
│       │       └── AppInitializer.kt           # 调用 sharedApp 启动入口，不重复组装业务
│       ├── androidMain/kotlin/com/company/app/  # 共享 App 模块的 Android actual 实现
│       ├── desktopMain/kotlin/com/company/app/  # 共享 App 模块的 Desktop actual 实现
│       └── commonTest/kotlin/com/company/app/
├── feature/                                     # 按业务域拆分的 KMP 模块
│   ├── authentication/
│   ├── project/
│   ├── user/
│   ├── notification/
│   └── settings/
├── core/                                        # 跨业务域基础模块
│   ├── common/                                  # Result、Dispatcher、基础类型与工具
│   │   └── src/commonMain/kotlin/com/company/core/common/config/AppEnvironment.kt # 非 UI 共享公开配置与第三方常量
│   ├── model/                                   # 跨 Feature 稳定共享的领域模型
│   ├── designsystem/                            # 非 UI 语义 Token；SwiftUI／Compose 分别映射
│   ├── navigation/                              # 非 UI 导航身份与契约；不持有 UI 组件
│   ├── network/                                 # Ktor Client、认证拦截、错误映射
│   ├── database/                                # 路径、Driver、Migration 基础；不持有 Feature 表
│   ├── datastore/                               # Settings、KeyValue 存储适配
│   ├── platform/                                # 平台能力抽象与 expect 声明
│   └── testing/                                 # 测试 Fixture、Fake、Coroutine Rule
├── build-logic/                                 # 统一 Gradle Convention Plugin
│   └── convention/
├── gradle/
│   └── libs.versions.toml                       # 唯一版本目录
├── e2e/                                         # 按当前端需要建立的主流程检查；不预建独立验收系统
├── docs/
├── settings.gradle.kts
├── build.gradle.kts
└── gradle.properties
```

## 3. Feature 标准目录模板

每个 Feature 的共享业务使用独立 KMP Gradle 模块，Domain／Data／DI 分层不变。Presentation 保持同一业务域命名，在 composeApp 或 Apple 宿主中实现，不把 Compose 放进 Apple 共享业务 Framework。没有业务归属的代码不得进入 Feature。

```text
feature/project/
├── build.gradle.kts
└── src/
    ├── commonMain/
    │   ├── kotlin/com/company/feature/project/
    │   │   ├── domain/
    │   │   │   ├── model/
    │   │   │   │   └── Project.kt
    │   │   │   ├── repository/
    │   │   │   │   └── ProjectRepository.kt
    │   │   │   └── usecase/
    │   │   │       ├── GetProjectsUseCase.kt
    │   │   │       └── CreateProjectUseCase.kt
    │   │   ├── data/
    │   │   │   ├── remote/
    │   │   │   │   ├── ProjectApi.kt
    │   │   │   │   └── dto/ProjectDto.kt
    │   │   │   ├── local/
    │   │   │   │   ├── ProjectDao.kt
    │   │   │   │   └── entity/ProjectEntity.kt
    │   │   │   ├── mapper/
    │   │   │   │   └── ProjectMapper.kt
    │   │   │   └── repository/
    │   │   │       └── ProjectRepositoryImpl.kt
    │   │   ├── di/
    │   │   │   └── ProjectModule.kt
    │   │   └── ProjectFeature.kt                # Feature 的非 UI 公开入口：业务门面与 DI 注册
    │   └── resources/
    ├── macosMain/
    │   └── kotlin/com/company/feature/project/
    │       └── ProjectPlatformModule.kt           # Mac 系统能力 actual
    ├── androidMain/
    │   └── kotlin/com/company/feature/project/
    │       └── ProjectPlatformModule.kt
    ├── iosMain/
    │   └── kotlin/com/company/feature/project/
    │       └── ProjectPlatformModule.kt
    ├── desktopMain/
    │   └── kotlin/com/company/feature/project/
    │       └── ProjectPlatformModule.kt
    ├── commonTest/
    │   └── kotlin/com/company/feature/project/
    ├── androidUnitTest/
    ├── macosTest/
    ├── iosTest/
    └── desktopTest/
```

## 4. Kotlin Source Set 规则

| Source Set | 放置内容 | 禁止内容 |
| --- | --- | --- |
| 业务模块 `commonMain` | 非 UI 模型、Use Case、Repository、Ktor 调用、Room DAO、Koin Core Module | Compose、SwiftUI、页面生命周期、平台 SDK 与原生句柄 |
| `composeApp/commonMain` | 仅 Android／Windows 共享的 Compose UI、展示 ViewModel、导航和 UiState | Apple 目标、业务规则副本、平台 SDK |
| `macosMain` | Mac actual、Darwin Engine、数据库路径／驱动及必要 AppKit／Foundation 互操作 | 业务规则副本、SwiftUI 页面 |
| `androidMain` | Android Context、Android Room Driver、OkHttp Engine、Android 权限与系统能力的 actual 实现 | 业务规则、Feature Screen、可共享的 Use Case |
| `iosMain` | iOS Room Driver、Darwin Engine、iOS 系统能力的 actual 实现、Swift/Objective-C 互操作入口 | 业务规则、Feature Screen、可共享的 Use Case |
| `desktopMain` | Windows 文件与系统能力 actual、SQLite Driver、CIO Engine；Compose Window 仅在对应 UI 宿主 | 业务规则、Feature Screen、可共享的 Use Case |
| `commonTest` | 非 UI 模块验证 Domain、Use Case、Mapper；composeApp 验证展示状态 | 混入无关平台测试 API 或以模拟结果代替真实验收 |
| `macosTest` | Mac 专属平台适配测试 | 跨端业务规则副本 |
| `androidUnitTest` | Android 专属平台适配测试 | 跨端业务规则测试 |
| `iosTest` | iOS 专属平台适配测试 | 跨端业务规则测试 |
| `desktopTest` | Desktop 专属平台适配测试 | 跨端业务规则测试 |

| 平台能力场景 | 固定实现 |
| --- | --- |
| 共享层声明 | 在能力所属模块的 `commonMain` 声明普通能力接口与 `expect` 工厂，系统实现用 `actual` 构造并注入；领域接口不必全部改为 expect。 |
| Mac 实现 | 在能力所属模块的 `macosMain` 提供 actual，封装 Mac 系统能力。 |
| Android 实现 | 在对应模块的 `androidMain` 使用 `actual` 实现，并封装 Android SDK。 |
| iOS 实现 | 在对应模块的 `iosMain` 使用 `actual` 实现，并封装 iOS SDK。 |
| Desktop 实现 | 在对应模块的 `desktopMain` 使用 `actual` 实现，并封装 Windows JVM Desktop 系统能力；统一使用 jvm("desktop") 目标。 |
| 业务层调用 | 只依赖 `commonMain` 声明，禁止检查平台类型并分支调用。 |

## 5. 数据与状态流

```text
SwiftUI 页面／Compose Screen → 展示对象 → sharedApp 门面 → Use Case
Use Case → Repository Interface ← Repository Implementation
Repository Implementation → Ktor API / Room DAO / DataStore
```

| 模块 | 固定职责 | 禁止事项 |
| --- | --- | --- |
| SwiftUI 页面／Compose Screen | 接收共享状态，渲染界面并发送用户意图；SwiftUI 经桥接、Compose 直接调用 sharedApp 门面 | 直接调用 Ktor、Room、DAO、Repository 或复制业务规则 |
| 展示对象／ViewModel | 将用户意图转为 sharedApp 调用，维护展示状态；Compose 可通过 UiEffect 发出效果 | 存放 DTO、SQL、导航图定义 |
| Use Case | 一个用户意图对应一个业务动作，执行领域规则 | 调用 Compose API、访问平台 API、返回 DTO |
| Repository Interface | 在 Domain 定义业务需要的数据契约 | 暴露 Ktor、Room、DTO、Entity 类型 |
| Repository Implementation | 在 Data 实现远端与本地数据协调、缓存和 Mapper | 被其他 Feature 的内部代码直接导入 |
| Ktor API / Room DAO | 执行协议请求与数据库读写 | 包含业务决策与界面状态 |

| 状态类型 | 固定位置 | 固定实现 |
| --- | --- | --- |
| Screen 状态 | 对应 UI 工程的业务 `presentation` 目录 | Compose 由 ViewModel 单向输出；SwiftUI 展示对象订阅同一共享业务状态。 |
| 用户事件 | 对应 UI 工程的业务 `presentation` 目录 | Compose 使用 sealed interface；SwiftUI 由本端动作调用门面，不复制业务校验。 |
| 一次性效果 | Compose 业务 `presentation` 目录 | `SharedFlow<UiEffect>` 仅承载 Compose 导航与提示等展示效果；需要可靠确认的操作保存状态，不能依赖无订阅时可能丢失的事件；平台授权由 actual 与宿主协作。 |
| 列表刷新与加载 | ViewModel 的 `UiState` | 使用不可变状态对象，不建立全局页面状态 Store。 |
| 跨 Feature 会话状态 | `core:common` 的 `SessionManager` | 使用 `StateFlow` 暴露只读会话状态。 |
| 本地设置与 Token | `core:datastore` | 设置数据使用 DataStore；Token 使用平台安全存储实际实现。 |

## 6. 导航与依赖注入

### 6.1 Navigation Compose Multiplatform

本节仅用于 Android／Windows；Apple 在 SwiftUI 宿主维护导航栈及展示状态。两类导航只传身份，均通过 sharedApp 操作业务。

| 内容 | 固定位置 | 规则 |
| --- | --- | --- |
| 类型安全路由 | `composeApp/.../navigation/Routes.kt` | 每个目的地使用 `@Serializable` 对象或数据类定义。 |
| 根导航图 | `composeApp/.../navigation/AppNavHost.kt` | 只注册 Compose 展示入口和嵌套路由图，不编排业务流程。 |
| Feature 导航入口 | `composeApp/.../feature/<feature>/presentation/ProjectEntry.kt` | 提供 Compose 页面与路由入口，与非 UI ProjectFeature.kt 分离。 |
| 导航触发 | ViewModel 发送 `UiEffect.Navigate`，Screen 调用 `NavController` | ViewModel 不持有 `NavController`。 |
| Deep Link | `composeApp/.../navigation/AppNavHost.kt` | 与目的地一起声明，并使用端到端测试覆盖。 |

### 6.2 Koin

| 内容 | 固定位置 | 规则 |
| --- | --- | --- |
| Core Module | 每个 `core:*` 模块的 `commonMain/.../di` | 注册该模块对外提供的单例与工厂。 |
| Feature Module | `feature/<feature>/commonMain/.../di/<Feature>Module.kt` | 注册 Repository 实现及 Use Case；展示 ViewModel 在对应 UI 层注册。 |
| 应用聚合 | `sharedApp/.../di/AppModule.kt` | 唯一聚合非 UI Core 与 Feature 业务依赖；composeApp 的 UiModule 仅注册展示依赖。 |
| Android 启动 | `androidApp/MainActivity.kt` | 应用启动时通过 sharedApp 初始化一次业务依赖，再创建 Compose 内容；不随 Activity 重建重复初始化。 |
| iOS 启动 | `iosApp/iOSApp.swift` | 在创建 SwiftUI 根页面前调用 sharedApp 非 UI 启动入口，不创建 Compose UIViewController。 |
| Mac 启动 | `macosApp` 的 SwiftUI App 入口 | 创建 SwiftUI 根页面前调用 sharedApp 非 UI 启动入口。 |
| Desktop 启动 | `desktopApp/src/main/kotlin/.../Main.kt` | 在创建 Windows Compose Window 前通过 sharedApp 初始化业务依赖。 |
| 注入规则 | 所有业务类使用构造函数注入 | 禁止在 Domain、Use Case、Repository 中使用 `KoinComponent` 定位依赖。 |

## 7. Core 模块职责

| 模块 | 职责 | 禁止放入 |
| --- | --- | --- |
| `core:common` | `AppResult`、Coroutine Dispatcher、时钟、基础错误、SessionManager | Feature 专属模型、业务用例 |
| `core:model` | 两个及以上 Feature 稳定共享的领域模型 | API DTO、Room Entity、仅单 Feature 模型 |
| `core:designsystem` | 非 UI 语义 Token；两类 UI 分别映射主题与控件 | SwiftUI／Compose 依赖、业务组件；Compose 通用控件放 composeApp/designsystem |
| `core:navigation` | 非 UI 导航身份与参数契约 | 导航控制器、UI 组件、业务流程 |
| `core:network` | Ktor Client、认证插件、序列化、网络错误映射 | Feature API、业务 DTO、业务请求参数 |
| `core:database` | 数据库路径、Driver 与迁移基础 | Feature 的 Database、DAO、Entity 与查询语义，留在所属数据模块 |
| `core:datastore` | 设置存储、安全存储接口与平台 actual 实现 | Feature 专属缓存键与业务缓存策略 |
| `core:platform` | 平台能力的 expect 声明和 actual 实现 | 业务规则、Feature UI |
| `core:testing` | 非 UI Fixture、Fake、Test Dispatcher；Compose 测试工具留 UI 测试模块 | 生产业务代码 |

## 8. 代码放置决策表

新增文件按“工程／业务归属 → 职责目录 → Source Set”连续判断；表中各步可组合，不以第一次命中提前结束。

| 顺序 | 判断问题 | 放置位置 |
| --- | --- | --- |
| 1 | 是否为应用启动或平台工程配置？ | macosApp／iosApp 原生工程，或 androidApp／desktopApp |
| 2 | 是否为业务门面、跨业务组装或业务 DI 聚合？ | sharedApp；不进入 composeApp |
| 3 | 是否为页面、组件、导航或展示状态？ | Apple 宿主对应业务目录，或 composeApp 的 feature/<feature>/presentation；可复用 Compose 控件放其 designsystem |
| 4 | 是否属于明确业务域的模型、接口、用例或规则？ | feature/<feature>/domain |
| 5 | 是否为该业务的 API、DTO、DAO、Entity、Mapper 或 Repository 实现？ | feature/<feature>/data |
| 6 | 是否为跨 Feature 稳定复用的非 UI 能力？ | 对应 core:* 模块，不反向依赖 Feature |
| 7 | 上述 Kotlin 实现是否访问平台 SDK？ | 在已确定模块内选择 macosMain／iosMain／androidMain／desktopMain，普通共享代码放 commonMain；业务规则不做平台副本 |
| 8 | 是否仍无法归属？ | 先澄清职责，优先留在所属业务内部；禁止新建顶层 common、utils、service、manager 杂物目录 |

## 9. 模块依赖规则

```text
macosApp / iosApp → sharedApp → feature:* → core:*
androidApp / desktopApp → composeApp → sharedApp → feature:* → core:*
core:* → 更基础的 core:*
```

| 规则 | 要求 |
| --- | --- |
| Feature 间依赖 | 禁止 Feature 直接依赖另一个 Feature；跨业务组装在 `sharedApp` 完成，业务规则仍在所属 Feature，Compose 仅编排展示。 |
| Feature 公开 API | `ProjectFeature.kt` 提供非 UI 业务门面及 DI 入口，由 sharedApp 聚合；公开合同明确声明，禁止跨模块导入私有实现。 |
| Domain 依赖 | Domain 只能依赖 Kotlin 标准库、Coroutines 和 `core:common`、`core:model`。 |
| Data 依赖 | Data 可以依赖 Domain、`core:network`、`core:database`、`core:datastore`。 |
| Presentation 依赖 | Presentation 通过 sharedApp 公开合同调用业务，可使用非 UI Token 与自身 UI 控件；不得直接依赖 Ktor、Room、DataStore 或 Feature 私有实现。 |
| Core 依赖 | Core 禁止依赖 sharedApp、composeApp、各宿主与 Feature。 |
| 自动检查 | 依赖分析配合显式 Gradle 模块／包边界检查；单一插件不能代替层内私有实现边界校验。 |


## 11. 测试边界

仅运行当前平台和已交付平台受影响的必要检查；文档调整只检查一致性、引用与差异，不启动构建。页面订阅与试听随页面释放，已创建任务由应用级业务层持有，不能放入展示 ViewModel 的页面生命周期。

| 测试类型 | 固定位置 | 验证范围 |
| --- | --- | --- |
| 跨端单元测试 | 非 UI 模块的 commonTest | Use Case、Domain 规则、Mapper 与共享业务状态 |
| Mac 平台测试 | 能力模块的 macosTest | Mac actual、数据库驱动及系统适配 |
| SwiftUI 验证 | macosApp／iosApp 对应测试与真实主流程 | 页面、桥接、订阅与离页清理，不以接口存在代替验收 |
| Android 平台测试 | `<module>/src/androidUnitTest/` | Android actual、Room Android Driver、Android 平台适配 |
| iOS 平台测试 | `<module>/src/iosTest/` | iOS actual、Room iOS Driver、iOS 平台适配 |
| Desktop 平台测试 | `<module>/src/desktopTest/` | Desktop actual、Room Bundled SQLite Driver、Desktop 平台适配 |
| Compose UI 测试 | composeApp 的测试 Source Set | Screen 的加载、错误、空态和用户事件 |
| 端到端测试 | 按当前端主流程需要建立 | 登录、关键创建流程、原支付与 Deep Link；不预建独立验收平台 |

