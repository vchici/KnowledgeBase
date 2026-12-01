# 启动任务 V2 改造说明

## 背景

冷启动优化：将首帧前「实际工作可延后」的启动任务改造为 V1/V2 双版本，通过 `StartupInitConfigSupplier` 的 `getSwitchableTask()` 按 `harmonyStartupTaskSwitch` 配置二选一。配套改动统一收敛在 `startup-task-lazy-import-v2.patch`。

改造总览（框架原则、7 任务收益矩阵、云推总闸、刻意不改与伙伴反馈）见 [修改代码说明](04-修改代码说明.md)。

核心手段只有三种，所有 V2 都是这三者的组合：

1. **import lazy**：V2 文件内的业务 SDK/重模块转 `import lazy`，模块求值移出启动期（对应实测 R-1「未使用模块 1132ms」）；
2. **延时机**：`execute`/`onLaunchFinish` 里的重活挪到 `onLaunchFinish`（首帧后）、`onPageAboutToAppear`（页面触发）或 `onRequired`（`StartupScheduler.requireTask()` 业务触发）；
3. **降 needWait**：去掉无意义的首帧前等待。

回退方式：配置把任务的 desired impl 切回 V1 即可，无需回滚代码。

## 通用接入范式（supplier 侧）

每个任务在 supplier 固定 5 处改动，以 EmotionInitModule 为例：

```ets
// ===== V1 原 supplier 写法：静态 import + 任务数组直接引用 =====
import { emotionInitModule } from '../tasks/EmotionInitModule';
      emotionInitModule,

// ===== V2 写法：import 转 lazy（二选一只加载被选中分支）+ 引入 V2 + case + 数组切换 =====
import lazy { emotionInitModule } from '../tasks/EmotionInitModule';
import lazy { emotionInitModuleV2 } from '../tasks/v2/EmotionInitModuleV2';
    case 'EmotionInitModule': return emotionInitModule      // getV1Task
    case 'EmotionInitModule': return emotionInitModuleV2    // getV2Task
      getSwitchableTask('EmotionInitModule'),
```

以下各节只列**任务文件本身**的 V1→V2 对比，supplier 范式不再重复。

> VerifyInitTaskV2 为先前批次已有，不在本说明范围内。

---

## 一、EmotionInitModuleV2（表情数据）

**V1 行为**：`execute` 为空，`onLaunchFinish` 里 `EmotionManager.getInstance().init()`（登录事件订阅 + 表情数据全量加载）。

**V2 改动**：
- init 整体延后，触发点为 `onRequired`（预留 `requireTask` 通道）+ `onPageAboutToAppear('CHAT')`；
- init 前后加 hitrace 埋点、类内防重守卫（TRACE_ID=12）；`social_emotion` 在 V1 已是 lazy，模块图收益来自 supplier 层二选一加载。

#### V1→V2 代码对比

**改动点 1：init 从 `onLaunchFinish` 移到 `onRequired` + CHAT 页触发，加防重与埋点**

```ets
// ===== V1 =====
class EmotionInitModule extends StartupModule {
  execute(): void {
  }

  onLaunchFinish(): void | Promise<void> {
    KLog.i('EmotionInit','onLaunchFinish','onLaunchFinish');
    EmotionManager.getInstance().init()
  }
}

// ===== V2 =====
class EmotionInitModuleV2 extends StartupModule {
  name(): string {                        // 新增：覆盖注册名（基类默认返回类名会带 V2 后缀）
    return 'EmotionInitModule';
  }

  execute(): void {
  }

  onRequired(): void {                    // 新增触发点 1：requireTask 通道
    this.doInit()
  }

  onPageAboutToAppear(): void {           // 新增触发点 2：CHAT 页
    this.doInit()
  }

  private doInit(): void {
    if (this.inited) {                    // 新增防重（EmotionManager.init 自带幂等，双保险）
      return
    }
    this.inited = true
    hitrace.startTrace('EmotionInitModuleV2.doInit', TRACE_ID)
    KLog.i(TAG, 'doInit', 'emotion lazy init')
    EmotionManager.getInstance().init()   // 与 V1 同一句调用，仅时机变化
    hitrace.finishTrace('EmotionInitModuleV2.doInit', TRACE_ID)
  }
}
```

**改动点 2：新增页面关联（V1 无此钩子）**

```ets
  // ===== V2 新增：表情数据的主要落点是 IM 会话/聊天页 =====
  relatePageCodes(): collections.Array<string> {
    return new collections.Array<string>('CHAT')
  }
```

**import 说明**：`social_emotion` 在 V1 已是 `import lazy`，任务文件内不变；V2 的模块图收益来自 supplier 层二选一。

**目的**：冷启动即拉取表情全量数据 + 解码基础 emoji PixelMap 的链路，只为 IM/评论区服务；延后到聊天页打开时才发生。`EmotionManager.init` 自带 `isInitialized` 幂等守卫，双触发安全。

**已知风险**：feed 评论区无页面钩子、`checkEmotionDataReady(false)` 不自愈，未进过 CHAT 页时 feed 评论表情可能无数据（依赖 SDK 的 `getEnableEmotionInitOnManagerCreate` 开关兜底）——灰度需实测，回退切 V1。

---

## 二、PostInitModuleV2（发布/资源预下载）

**V1 行为**：`execute` 中隐私同意门槛包裹：资源预下载（原本已 setTimeout）、`subscribeDownLoad`、发布缓存清理 handler 注册、PEAK 创作者画像 init。

**V2 改动**：隐私门槛整块原样搬到 `onLaunchFinish` + `onRequired`，逻辑零修改；`privacy_manager`/`post_api`/`resource`/`ioc` 转 lazy（TRACE_ID=13）。

#### V1→V2 代码对比

**改动点：隐私门槛整块从 `execute` 移到 `onLaunchFinish` + `onRequired`，内部逻辑零修改**

```ets
// ===== V1 =====
class PostInitModule extends StartupModule {
  async execute() {
    PrivacyAgreementManager.runTaskWithAgreePrivacyCheck(() => {
      this.preDownload()
      //订阅外部带入事件
      const postPlugin = PluginManager.get<IExternalPostPlugin>(PluginTypes.IExternalPostPlugin)
      postPlugin.subscribeDownLoad()
      // 注册发布临时缓存清理 Handler，供存储空间「可清数据管理」统计与清理
      postPlugin.registerStorageCleanHandler?.()
      // PEAK 创作者画像：读取 system/startup 下发的 posterIntelligentData 并透传给 KMP（含 MMKV 兜底 + 后续更新订阅）
      PEAKCreatorSignalUtil.init()
    });
  }
}

// ===== V2 =====
class PostInitModuleV2 extends StartupModule {
  name(): string {
    return 'PostInitModule';
  }

  private inited: boolean = false

  execute(): void {
  }

  onRequired(): void {
    this.doInit()
  }

  async onLaunchFinish() {
    this.doInit()
  }

  private doInit(): void {
    if (this.inited) {                     // 新增防重
      return
    }
    this.inited = true
    hitrace.startTrace('PostInitModuleV2.doInit', TRACE_ID)
    KLog.i(TAG, 'doInit', 'post lazy init')
    PrivacyAgreementManager.runTaskWithAgreePrivacyCheck(() => {   // 隐私门槛原样搬移
      this.preDownload()
      //订阅外部带入事件
      const postPlugin = PluginManager.get<IExternalPostPlugin>(PluginTypes.IExternalPostPlugin)
      postPlugin.subscribeDownLoad()
      // 注册发布临时缓存清理 Handler，供存储空间「可清数据管理」统计与清理
      postPlugin.registerStorageCleanHandler?.()
      // PEAK 创作者画像：读取 system/startup 下发的 posterIntelligentData 并透传给 KMP（含 MMKV 兜底 + 后续更新订阅）
      PEAKCreatorSignalUtil.init()
    });
    hitrace.finishTrace('PostInitModuleV2.doInit', TRACE_ID)
  }
}

// preDownload 保持 V1 原样（原本就已 setTimeout 异步）
```

**import 对比**：`privacy_manager` 由静态转 lazy（`post_api`/`resource`/`ioc` V1 已是 lazy）。

```ets
// V1: import { PrivacyAgreementManager } from 'privacy_manager';
// V2: import lazy { PrivacyAgreementManager } from 'privacy_manager';
```

**目的**：发布域初始化移出 execute 波（首帧前窗口）。发布是重用户交互动作，首帧后初始化完全无感。

---

## 三、KopInitModuleV2（KDS 动态 bundle 预加载）

**V1 行为**：`execute` 里 `KwaiKopPushManager.register()` + `Kop.init()`；`onLaunchFinish` 做 COLD_START preload（隐私门槛）；前台/后台切换 preload 类型。

**V2 改动**：
- init（register + Kop.init）延后到 `onLaunchFinish` + `onRequired`，`mHasInit` 门控保证 init 前不误触发 preload；
- preload 时序、`needWait` 的 kswitch（`kds_bundle_harmony_kop_init_need_wait`）、前台/后台逻辑**全部保持 V1 原样**；
- `kop`/`kop_init` 转 lazy；`KopBundlePreloadType` 保留静态 import（需作类型注解）。

#### V1→V2 代码对比

**改动点 1：`execute` 清空，register + init 挪入 `doInit`（由 `onLaunchFinish` / `onRequired` 触发）**

```ets
// ===== V1 =====
class KopInitModule extends StartupModule {
  private mHasInit: boolean = false

  async execute(appContext: common.ApplicationContext) {
    KwaiKopPushManager.register()          // execute 波同步执行
    Kop.init(getKopConfig())
    this.mHasInit = true
  }

  async onLaunchFinish() {
    if (!this.mHasInit) {
      return
    }
    PrivacyAgreementManager.runTaskWithAgreePrivacyCheck(() => {
      Kop.preload("", false, KopBundlePreloadType.COLD_START)
    })
  }
}

// ===== V2 =====
class KopInitModuleV2 extends StartupModule {
  name(): string {
    return 'KopInitModule';
  }

  private mHasInit: boolean = false

  execute(appContext: common.ApplicationContext): void {
  }                                        // 清空，init 整体延后

  onRequired(): void {                     // 新增触发点
    this.doInit()
  }

  async onLaunchFinish() {
    this.doInit()                          // 先 init，再走原 preload 逻辑
    if (!this.mHasInit) {
      return
    }
    PrivacyAgreementManager.runTaskWithAgreePrivacyCheck(() => {   // 与 V1 完全一致
      Kop.preload("", false, KopBundlePreloadType.COLD_START)
    })
  }

  private doInit(): void {
    if (this.mHasInit) {                   // 防重
      return
    }
    hitrace.startTrace('KopInitModuleV2.doInit', TRACE_ID)
    KLog.i(TAG, 'doInit', 'kop lazy init')
    KwaiKopPushManager.register()          // 与 V1 execute 相同的两行
    Kop.init(getKopConfig())
    this.mHasInit = true
    hitrace.finishTrace('KopInitModuleV2.doInit', TRACE_ID)
  }
}
```

**改动点 2：import 拆分——重的 SDK 转 lazy，类型注解常量保留静态**

```ets
// ===== V1：全部静态 =====
import { Kop } from "kop"
import { KopBundlePreloadType } from 'kop/src/main/ets/KopDefines';
import { getKopConfig, KwaiKopPushManager } from 'kop_init';
import { SwitchConfigManager } from 'kmp_export';
import { KLog } from '@kwai/kscobiwan'
import { PrivacyAgreementManager } from 'privacy_manager';

// ===== V2：仅 KopDefines（轻量常量文件 + 作类型注解）保留静态，SDK 全部 lazy =====
import { KopBundlePreloadType } from 'kop/src/main/ets/KopDefines';
import lazy { Kop } from 'kop';
import lazy { getKopConfig, KwaiKopPushManager } from 'kop_init';
import lazy { SwitchConfigManager } from 'kmp_export';
import lazy { KLog } from '@kwai/kscobiwan';
import lazy { PrivacyAgreementManager } from 'privacy_manager';
```

**未改动**：`needWait()`（kswitch 门控）、`onForeground`/`onBackground` 的 preload 类型切换逻辑与 V1 逐行一致。

**目的**：kop 动态 bundle 框架的同步 init 移出首帧窗口，preload 仍正常发生。

**已知风险**：首帧若直依赖 `Kop.init` 的 KDS 卡片会变慢——kswitch 与 V1/V2 开关双重可回退。

**⚠️ 当前状态（2026-11-18）：灰度暂停，supplier 中临时强制走 V1。**

线上捕获一例 kop 相关 cpp crash（Mate 60 Pro / 14.10.40，`SIGSEGV(SEGV_MAPERR)@0x40`），链路已符号化定位：

```
KSHomeDynamicSidebarVM.innerInit（首页侧边栏抽屉动态卡片）
 → TKContainer.asyncCreateView → BundleManager.loadBundle → Kop.loadBundle
 → Kop::loadBundleLocalFirst → KskAssetManager::loadAsset
 → KSKLog<const char*> +48 解引用空指针 → SIGSEGV
```

crash 前 21ms 伴随 `NativePreferences: KDS***/TK-S*** load failed` 两条日志。嫌疑机制：V2 把 `Kop.init()`（native 环境/资产管理器初始化）从 execute 波延后到 `onLaunchFinish`，若进程为后台冷启动或首帧未及时到达，init 会晚于业务侧首次 `loadBundle`，`KskAssetManager` 全局状态为空 → 正好命中此 crash；V1 的 execute 波同步 init 掩盖了该竞态。**尚未证实**（需 V1 包复现对照）。

因此 supplier 中该任务的调用点由 `getAbForcedTask('KopInitModule')` 临时改为直接引用 V1 对象，**crash 定案后恢复**。若确认 V2 回归，修法为：V2 里把 `Kop.init()` 保留在 execute 波（仅延后 `KwaiKopPushManager.register()` 与 COLD_START preload）。

---

## 四、KSSidebarMenuTaskV2（侧边栏菜单/红点）

**V1 行为**：`execute` 注册 3 个侧边栏菜单项（补贴/小店/离线下载）+ `HomeRedDotManager.onInitialize()`。

**V2 改动**：
- **拆两段**：菜单注册保留在 `execute` 波（文件注释要求先于增长任务，保守不动时序）；`HomeRedDotManager.onInitialize()` 延后到 `onLaunchFinish` + `onRequired`；
- `feed_home`（重模块）转 import lazy，模块图整体移出启动期；`ioc`/`ioc_sidebar` 因泛型类型注解保留静态 import（TRACE_ID=15）。

#### V1→V2 代码对比

**改动点 1：`execute` 里两个动作拆开——菜单注册保留 execute 波，红点 init 延后**

```ets
// ===== V1 =====
class KSSidebarMenuTask extends DependencyTaskBase {
  execute(appContext: common.ApplicationContext) {
    console.log('KSSidebarMenuTask execute');
    // 侧边栏任务初始化，在增长之前执行
    this.onSidebarMenuRegister()
    HomeRedDotManager.getInstance().onInitialize()    // 红点 init 与菜单注册捆绑在 execute 波
  }
}

// ===== V2 =====
class KSSidebarMenuTaskV2 extends DependencyTaskBase {
  name(): string {
    return 'KSSidebarMenuTask';
  }

  private mMenuRegistered: boolean = false
  private mRedDotInited: boolean = false

  execute(appContext: common.ApplicationContext) {
    // 菜单注册保持 execute 波时序，与 V1 一致（注释记载需先于增长任务完成注册）
    this.registerSidebarMenu()
  }

  async onLaunchFinish() {
    this.initRedDot()                       // 红点 init 延后到首帧后
  }

  onRequired(): void {
    this.registerSidebarMenu()              // requireTask 兜底：未注册则先注册
    this.initRedDot()
  }

  private initRedDot() {
    if (this.mRedDotInited) {               // 新增防重（V1 的 onInitialize 无守卫、依赖单次 execute）
      return
    }
    this.mRedDotInited = true
    hitrace.startTrace('KSSidebarMenuTaskV2.initRedDot', TRACE_ID)
    KLog.i(TAG, 'initRedDot', 'sidebar reddot lazy init')
    HomeRedDotManager.getInstance().onInitialize()   // 与 V1 同一句调用
    hitrace.finishTrace('KSSidebarMenuTaskV2.initRedDot', TRACE_ID)
  }

  private registerSidebarMenu() {
    if (this.mMenuRegistered) {             // 防重
      return
    }
    this.mMenuRegistered = true
    // 三个菜单注册代码与 V1 onSidebarMenuRegister 完全一致（补贴 211 / 快手小店 15 / 离线下载 122），未贴出
  }
}
```

**改动点 2：`feed_home` 转 lazy（`ioc`/`ioc_sidebar` 因泛型类型注解保留静态）**

```ets
// V1: import { HomeRedDotManager } from "feed_home";
// V2: import lazy { HomeRedDotManager } from "feed_home";
// V2: import lazy { KLog } from "@kwai/kscobiwan";   （V1 为静态）
```

**目的**：红点 init 与 feed_home 依赖图是本任务的主要模块求值成本，延后不影响抽屉菜单项的注册时序。

**⚠️ 当前状态（2026-11-18）：灰度暂停，supplier 中临时强制走 V1。**

该任务的 V2 只延后了 `HomeRedDotManager.onInitialize()`，菜单注册时序与 V1 一致，理论上与上述 kop crash 的 `loadBundle` 链路无因果。但 crash 现场（`KSHomeDynamicSidebarVM` → `BundleManager.loadBundle`）正是侧边栏抽屉的 KDS 动态卡片渲染，为排除一切干扰、把变量收敛到唯一嫌疑（KopInitModuleV2 的 init 延后），排查期间将本任务一并切回 V1。crash 定案后随 KopInitModuleV2 一起恢复。

---

## 五、NtpInitModuleV2（NTP 校时）

**V1 行为**：`execute` 只打日志；`needWait=true`（首帧前等待链包含本任务）；SNTP 请求在 `onForeground` 隐私门槛后才发。

**V2 改动**：**`needWait` true → false**；其余行为与 V1 完全一致；`network_access`/`privacy_manager` 转 lazy。

#### V1→V2 代码对比

**改动点 1：`needWait` true → false（唯一的语义变化）**

```ets
// ===== V1 =====
  needWait(): boolean {
    return true;                 // 首帧前等待链包含本任务，但真实请求在 onForeground（launch finish 之后）才发
  }

// ===== V2 =====
  needWait(): boolean {
    // NTP 请求实际发生在 onForeground（隐私同意门槛后），launch finish 之前无需等待本任务
    return false;
  }
```

**改动点 2：import 转 lazy（仅此一处，任务逻辑其余逐行一致）**

```ets
// ===== V1 =====
import { StartupModule } from '@kwai/ks-startup-scheduler';
import lazy { HttpSntpClient } from 'network_access';
import { PrivacyAgreementManager } from 'privacy_manager';

// ===== V2 =====
import { StartupModule } from '@kwai/ks-startup-scheduler';
import lazy { HttpSntpClient } from 'network_access';
import lazy { PrivacyAgreementManager } from 'privacy_manager';
```

**目的**：修复等待链语义错误——真实工作在 launch finish 之后的 onForeground，首帧前等待它毫无产出。这是「降 needWait」手段的唯一直接受益任务。

---

## 六、RedDotInitModuleV2（红点数据）

**V1 行为**：`execute` 空；`onLaunchFinish` 里 `RedDotManager.init()`；`onForeground` 转发红点 onForeground；priority=HIGH。

**V2 改动**：
- init 时机**保持 onLaunchFinish 不变**（V1 已是首帧后），收益在模块求值：`reddot` 转 import lazy，移出启动期；
- 新增 `onRequired` 触发 + `inited` 防重守卫；priority=HIGH 保持不变（TRACE_ID=18）。

#### V1→V2 代码对比

**改动点 1：init 时机不变（保持 `onLaunchFinish`），加 doInit 守卫 + `onRequired` 触发 + `onForeground` 防重**

```ets
// ===== V1 =====
class RedDotInitModule extends StartupModule {
  execute(): void | Promise<void> {}

  onLaunchFinish(): void | Promise<void> {
    KLog.i(TAG, '', 'onLaunchFinish')
    RedDotManager.getInstance().init()
  }

  onForeground(): void {
    KLog.i(TAG, '', 'onForeground')
    RedDotManager.getInstance().onForeground()      // 无守卫，无条件调用
  }
}

// ===== V2 =====
class RedDotInitModuleV2 extends StartupModule {
  name(): string {
    return 'RedDotInitModule';
  }

  private inited: boolean = false

  execute(): void | Promise<void> {}

  onRequired(): void {                              // 新增触发点
    this.doInit()
  }

  onLaunchFinish(): void | Promise<void> {          // 时机与 V1 一致
    this.doInit()
  }

  onForeground(): void {
    if (this.inited) {                              // 新增守卫（onLaunchFinish 必跑，实际等价）
      KLog.i(TAG, '', 'onForeground')
      RedDotManager.getInstance().onForeground()
    }
  }

  private doInit(): void {
    if (this.inited) {                              // 新增防重
      return
    }
    this.inited = true
    hitrace.startTrace('RedDotInitModuleV2.doInit', TRACE_ID)
    KLog.i(TAG, '', 'red dot lazy init')
    RedDotManager.getInstance().init()              // 与 V1 同一句调用
    hitrace.finishTrace('RedDotInitModuleV2.doInit', TRACE_ID)
  }
}
```

**改动点 2：`reddot`/`kscobiwan` 转 lazy（模块图收益的主来源）**

```ets
// V1: import { RedDotManager } from 'reddot';         → V2: import lazy { RedDotManager } from 'reddot';
// V1: import { KLog } from '@kwai/kscobiwan';         → V2: import lazy { KLog } from '@kwai/kscobiwan';
// TaskPriority.HIGH 两版一致，未改动
```

**目的**：红点 init 本身不重，重的是 `reddot` 模块图；时序不动、只做模块图延迟加载，零行为风险。

---

## 七、GuideSpotInitModuleV2（首页引导点）

**V1 行为**：`execute` 里完成 `GuideSpotDependencyInject.inject()`、两类插件注册（规则/服务扩展）、`GuideSpots.manager().init()`、3 个事件订阅（下发配置/登录/登出）；`onLaunchFinish` 做 signIn；前台/后台由 `enableGuideSpotKMP` kswitch 门控。

**V2 改动**：
- execute 整块延后到 `onLaunchFinish` + `onRequired`（doInit 防重）；
- `guide_spot`/`feed_home`/`kmp_export`/`config_api`/`login_event`/`user_model`/`eventbus`/`ioc` 共 8 个模块全部 import lazy（TRACE_ID=19）；
- onForeground/onBackground、signIn 的登录门控保持 V1 原样。

#### V1→V2 代码对比

**改动点 1：`execute` 整块（注入 + 注册 + init + 订阅）移入 `doInit`，由 `onLaunchFinish` / `onRequired` 触发**

```ets
// ===== V1 =====
class GuideSpotInitModule extends StartupModule {
  execute() {
    GuideSpotDependencyInject.inject()
    try {
      PluginManager.getAll<GuideSpotRegisterPlugin>(PluginTypes.GuideSpotRegisterPlugin)
        .forEach((plugin) => {
          plugin.registerGuideSpotRules()
        })
      PluginManager.getAll<GuideSpotServiceExtRegisterPlugin>(PluginTypes.GuideSpotServiceExtRegisterPlugin)
        .forEach((plugin) => {
          plugin.registerGuideSpotServiceExt()
        })
    } catch (error) {
      KLog.e(TAG, '', ' PluginManager.getAll ERROR:' + error)
    }

    GuideSpots.manager().init()
    KEventBus.subscribe(StartUpUpdateEvent.START_UP_UPDATE_EVENT, this.startUpUpdateCallback)
    KEventBus.subscribe(USER_LOGIN_EVENT, this.loginCallback)
    KEventBus.subscribe(USER_LOGOUT_EVENT, this.logoutCallback)
  }

  onLaunchFinish(): void | Promise<void> {          // 仅 signIn
    if (!QCurrentUser.isLogined()) {
      KLog.i('GuideSpotStartUp', '', 'onLaunchFinish skip signIn, user not login')
      return
    }
    this.syncGuideSpotsSignIn('onLaunchFinish')
  }
}

// ===== V2 =====
class GuideSpotInitModuleV2 extends StartupModule {
  name(): string {
    return 'GuideSpotInitModule';
  }

  private inited: boolean = false

  execute() {
  }                                                 // 清空

  onRequired(): void {                              // 新增触发点
    this.doInit()
  }

  async onLaunchFinish() {
    this.doInit()                                   // 先 init 再 signIn，保持 V1 的 init→signIn 顺序
    if (!QCurrentUser.isLogined()) {                // 原样保留
      KLog.i('GuideSpotStartUp', '', 'onLaunchFinish skip signIn, user not login')
      return
    }
    this.syncGuideSpotsSignIn('onLaunchFinish')
  }

  private doInit(): void {
    if (this.inited) {                              // 新增防重
      return
    }
    this.inited = true
    hitrace.startTrace('GuideSpotInitModuleV2.doInit', TRACE_ID)
    KLog.i(TAG, 'doInit', 'guide spot lazy init')
    GuideSpotDependencyInject.inject()
    try {
      PluginManager.getAll<GuideSpotRegisterPlugin>(PluginTypes.GuideSpotRegisterPlugin)
        .forEach((plugin) => {
          plugin.registerGuideSpotRules()
        })
      PluginManager.getAll<GuideSpotServiceExtRegisterPlugin>(PluginTypes.GuideSpotServiceExtRegisterPlugin)
        .forEach((plugin) => {
          plugin.registerGuideSpotServiceExt()
        })
    } catch (error) {
      KLog.e(TAG, '', ' PluginManager.getAll ERROR:' + error)
    }

    GuideSpots.manager().init()
    KEventBus.subscribe(StartUpUpdateEvent.START_UP_UPDATE_EVENT, this.startUpUpdateCallback)
    KEventBus.subscribe(USER_LOGIN_EVENT, this.loginCallback)
    KEventBus.subscribe(USER_LOGOUT_EVENT, this.logoutCallback)
    hitrace.finishTrace('GuideSpotInitModuleV2.doInit', TRACE_ID)
  }
}
// onForeground/onBackground（kswitch 门控）、syncGuideSpotsSignIn、三个回调与 V1 逐行一致，未改动
```

**改动点 2：import 全量 lazy 化（8 个模块移出启动期求值）**

```ets
// ===== V1（静态）=====
import { KEventBus } from '@kwai/eventbus';
import { GuideSpots, GuideSpotsPreferenceUtils } from 'kmp_export';
import { GuideSpotDependencyInject, GuideSpotRegisterPlugin, GuideSpotServiceExtRegisterPlugin } from 'guide_spot';
import { StartUpUpdateEvent } from 'config_api';
import { StartupManager } from 'config_api';
import { KLog } from '@kwai/kscobiwan';
import { USER_LOGIN_EVENT, USER_LOGOUT_EVENT } from 'login_event';
import { QCurrentUser } from 'user_model';
import { HomeGuideSpotsCountHelper, TabSpotRegistry } from 'feed_home';
import { PluginManager, PluginTypes } from 'ioc';
// SwitchConfigManager V1 已是 lazy

// ===== V2（除框架类型外全部 lazy）=====
import lazy { KEventBus } from '@kwai/eventbus';
import lazy { GuideSpots, GuideSpotsPreferenceUtils, SwitchConfigManager } from 'kmp_export';
import lazy { GuideSpotDependencyInject, GuideSpotRegisterPlugin, GuideSpotServiceExtRegisterPlugin } from 'guide_spot';
import lazy { StartUpUpdateEvent, StartupManager } from 'config_api';
import lazy { KLog } from '@kwai/kscobiwan';
import lazy { USER_LOGIN_EVENT, USER_LOGOUT_EVENT } from 'login_event';
import lazy { QCurrentUser } from 'user_model';
import lazy { HomeGuideSpotsCountHelper, TabSpotRegistry } from 'feed_home';
import lazy { PluginManager, PluginTypes } from 'ioc';
```

**目的**：引导点为首页动效类 UI，晚一个 launch-finish 周期无感；换来的 `guide_spot`/`feed_home` 模块图延迟加载收益较大。

**已知风险**：事件订阅晚一个窗口，极端时序（首帧后瞬间下发配置/登录登出）可能丢一次引导点更新，灰度实测。

---

## 八、RichTextinitModuleV2（富文本/表情解析）

**V1 行为**：`execute` 里判断 KRN 是否已初始化完成（AppStorage 快照）：已完成则立即注入表情 manager + 注册富文本解析器；否则订阅 `KRN_INITIALIZE_FINISH_EVENT`，事件到达时再做。

**V2 改动**：同一判断逻辑原样移到 `doInit`，由 `onLaunchFinish` + `onRequired` 触发（TRACE_ID=21）。

**目的**：解析器注册本身依赖 KRN 异步完成事件，首个 feed 页是视频流、无富文本渲染，延后到首帧后无感；同时 `krn`/`message_api` 的模块求值随分支选择延后。

**已知风险**：KRN 事件若在 execute～launchFinish 窗口内发出，V2 靠 `AppStorage('KRN_INITIALIZE_FINISH')` 快照兜底（事件与快照同为 KRN 完成时写入，理论闭合），灰度实测确认评论/IM 富文本表情正常。

#### V1→V2 代码对比

```ets
// ===== V1 =====
class RichTextinitModule extends StartupModule {
  execute(context: common.ApplicationContext): void | Promise<void> {
    if (AppStorage.get('KRN_INITIALIZE_FINISH') === true) {
      PluginManager.get<EmotionPlugin>(PluginTypes.EmotionPlugin).setEmojiManager()
      PluginManager.get<SocialRichTextPlugin>(PluginTypes.SocialRichTextPlugin).registerParsers()
    } else {
      KEventBus.subscribe(KRN_INITIALIZE_FINISH_EVENT, (value: KEventData<KrnInitializeFinishEvent>) => {
        PluginManager.get<EmotionPlugin>(PluginTypes.EmotionPlugin).setEmojiManager()
        PluginManager.get<SocialRichTextPlugin>(PluginTypes.SocialRichTextPlugin).registerParsers()
      });
    }
  }
}

// ===== V2 =====
class RichTextinitModuleV2 extends StartupModule {
  name(): string {
    return 'RichTextinitModule';
  }

  private inited: boolean = false

  execute(context: common.ApplicationContext): void | Promise<void> {
  }                                   // 清空

  onRequired(): void {                // 新增触发点
    this.doInit()
  }

  async onLaunchFinish() {
    this.doInit()
  }

  private doInit(): void {
    if (this.inited) {                // 新增防重
      return
    }
    this.inited = true
    hitrace.startTrace('RichTextinitModuleV2.doInit', TRACE_ID)
    if (AppStorage.get('KRN_INITIALIZE_FINISH') === true) {   // 判断逻辑与 V1 完全一致
      PluginManager.get<EmotionPlugin>(PluginTypes.EmotionPlugin).setEmojiManager()
      PluginManager.get<SocialRichTextPlugin>(PluginTypes.SocialRichTextPlugin).registerParsers()
    } else {
      KEventBus.subscribe(KRN_INITIALIZE_FINISH_EVENT, (value: KEventData<KrnInitializeFinishEvent>) => {
        PluginManager.get<EmotionPlugin>(PluginTypes.EmotionPlugin).setEmojiManager()
        PluginManager.get<SocialRichTextPlugin>(PluginTypes.SocialRichTextPlugin).registerParsers()
      });
    }
    hitrace.finishTrace('RichTextinitModuleV2.doInit', TRACE_ID)
  }
}
// import 两侧一致（message_api/ioc/eventbus/krn 均静态），无 import 改动
```

---

## 九、GrowthInitModuleV2（成长体系/气泡）

**V1 行为**：`execute` 里 `initGrowth()`（动态 import GrowthInitializer）+ `GrowthInitPlugin.execute`；`onLaunchFinish` 里 `initGrowthByLaunchFinished` + 插件收尾 + InviteCode 状态；前台/后台转发。

**V2 改动**：
- execute 的两步 init 延后到 `onLaunchFinish` + `onRequired`（doInit 防重，`onLaunchFinish` 保持**先 init 再收尾**的顺序）；execute 仅保存 appContext 供延后调用；
- 前台/后台转发加 `inited` 守卫；`growth_api` 的 import 保留静态（泛型类型注解），重图靠原有的动态 `await import` 天然延后（TRACE_ID=22）。

**依赖边说明**：`PuidInitTask` 在 `dependencies()` 声明等待 `GrowthInitModule`。V2 保持 `name()` 返回 V1 名，图不断边；但语义上 Puid 等到的是「任务壳执行完成」而 growth 重活已被延后（Puid 只读 kswitch + IOC 的 IPuidService，与 growth 无数据流，实际影响仅剩执行顺序弱化）。

**目的**：growth_api 模块图首次求值 + 气泡插件 init（实测约 7ms，R-26）移出首帧前窗口；气泡 UI 本身渲染在首帧之后。

#### V1→V2 代码对比

```ets
// ===== V1 =====
class GrowthInitModule extends StartupModule {
  async execute(appContext: common.ApplicationContext) {
    (await import('growth_api/src/main/ets/GrowthInitializer')).initGrowth();
    PluginManager.get<GrowthInitPlugin>(PluginTypes.GrowthInitPlugin).execute(appContext)
  }

  async onLaunchFinish() {
    (await import('growth_api/src/main/ets/GrowthInitializer'))
      .initGrowthByLaunchFinished();
    PluginManager.get<GrowthInitPlugin>(PluginTypes.GrowthInitPlugin).onLaunchFinish()
    PluginManager.get<InviteCodePlugin>(PluginTypes.InviteCodePlugin)?.setState(RequestTiming.COLD_START)
  }

  onForeground(): void | Promise<void> {
    GrowthIconBadgeGuide.onForeground()                              // 无守卫
    PluginManager.get<GrowthInitPlugin>(PluginTypes.GrowthInitPlugin).onForeground()
  }
}

// ===== V2 =====
class GrowthInitModuleV2 extends StartupModule {
  name(): string {
    return 'GrowthInitModule';
  }

  private inited: boolean = false
  private appContext: common.ApplicationContext | null = null

  execute(appContext: common.ApplicationContext) {
    this.appContext = appContext                       // 仅保存 context，init 延后
  }

  onRequired(): void {
    this.doInit()
  }

  async onLaunchFinish() {
    this.doInit()                                      // 先 init
    ;(await import('growth_api/src/main/ets/GrowthInitializer'))
      .initGrowthByLaunchFinished();                   // 再执行 V1 原有收尾，顺序保持
    PluginManager.get<GrowthInitPlugin>(PluginTypes.GrowthInitPlugin).onLaunchFinish()
    PluginManager.get<InviteCodePlugin>(PluginTypes.InviteCodePlugin)?.setState(RequestTiming.COLD_START)
  }

  onForeground(): void | Promise<void> {
    if (this.inited) {                                 // 新增守卫
      GrowthIconBadgeGuide.onForeground()
      PluginManager.get<GrowthInitPlugin>(PluginTypes.GrowthInitPlugin).onForeground()
    }
  }

  private async doInit(): Promise<void> {
    if (this.inited) {                                 // 防重
      return
    }
    if (!this.appContext) {                            // 依赖 execute 已保存 context
      return
    }
    this.inited = true
    hitrace.startTrace('GrowthInitModuleV2.doInit', TRACE_ID)
    ;(await import('growth_api/src/main/ets/GrowthInitializer')).initGrowth();   // 与 V1 相同
    PluginManager.get<GrowthInitPlugin>(PluginTypes.GrowthInitPlugin).execute(this.appContext)
    hitrace.finishTrace('GrowthInitModuleV2.doInit', TRACE_ID)
  }
}

// 依赖声明：V1 的 dependencies() 整段被注释、V2 也不声明，行为一致（PuidInitTask 被动等待本任务）
```

---

## 灰度开关接入点（给平台同学）

配置键：`harmonyStartupTaskSwitch`（KSwitch 下发 → SP 持久化，见 `StartupTaskSelector`）。格式中每个任务名配 `desiredImplName`：

- 不配置 / master 关闭 → 全部走 V1（与线上行为一致）；
- 任务 X 配置为 `XV2` → 走延后版本，可单独灰度、单独回退；
- debug/test 包且无任何下发时，`StartupTaskSelector` 有本地兜底默认配置（全部走 V2），仅用于本机验证，release 包无此行为。

## A/B 验证开关（当前状态）

`StartupInitConfigSupplier` 中的 `AB_FORCE_IMPL` 常量是这 9 个任务的**唯一强制开关**（优先级高于配置链）：

```ets
const AB_FORCE_IMPL: 'NONE' | 'V2' | 'V1' = 'V1';   // 当前值
```

- `'V2'` → 9 个任务强制走 V2（第一轮验证态）；
- `'V1'` → 9 个任务强制走 V1（**当前值**，kop crash 排查对照轮）；
- `'NONE'` → 恢复 `getSwitchableTask` 正常配置链（灰度态，**提交前必须置回**）。

trace 中强制态带 `StartupTask.<任务名>.V1/V2.ABForce` 标签，可直接区分轮次。

**2026-11-18 变更记录**：14.10.40 线上复现一例 kop cpp crash（`SIGSEGV @ libkop.so KskAssetManager::loadAsset → KSKLog` 解空，见第三节），嫌疑指向 KopInitModuleV2 将 `Kop.init` 延后到 launchFinish 的时序竞态。因此将 `AB_FORCE_IMPL` 从 `'V2'` 置为 `'V1'`（整组对照），待 V1 包复现测试定案后：确认与 V2 无关 → 置 `'V2'` 继续；确认 V2 回归 → 修正 Kop V2 init 时机后重新验证。

| 任务名 | V2 触发机制 | 当前状态 |
|---|---|---|
| EmotionInitModule | onRequired + CHAT 页 | AB_FORCE_IMPL='V1' 强制 V1 |
| PostInitModule | onLaunchFinish / onRequired | 同上 |
| KopInitModule | onLaunchFinish / onRequired | 同上（**crash 排查嫌疑任务**） |
| KSSidebarMenuTask | initRedDot: onLaunchFinish / onRequired；菜单注册保持 execute | 同上（随 Kop 一并对照） |
| NtpInitModule | 行为同 V1，仅降 needWait | 同上 |
| RedDotInitModule | onLaunchFinish / onRequired | 同上 |
| GuideSpotInitModule | onLaunchFinish / onRequired | 同上 |
| RichTextinitModule | onLaunchFinish / onRequired（KRN 完成判断原样保留） | 同上 |
| GrowthInitModule | onLaunchFinish / onRequired | 同上 |

全部任务均有 `onRequired` 兜底钩子：业务侧可在需要时 `StartupScheduler.requireTask('<任务名>')` 强制提前初始化。
