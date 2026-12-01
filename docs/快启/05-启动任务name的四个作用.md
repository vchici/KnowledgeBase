# 启动任务 name 的四个作用

`name()` 是任务在启动框架内的**唯一身份**。框架不持有任务实例的引用，四类机制都以 name 字符串为索引——改名即断链，同名即零迁移。

## 一览

| 作用 | 使用方 | 机制 | 改名的后果 |
|---|---|---|---|
| 依赖调度 | 其他任务的 `dependencies()` | 按 name 建 DAG，决定 execute 波次与执行顺序 | 依赖边指向不存在的节点，顺序错乱或下游提前执行 |
| 页面绑定 | `relatePageCodes()` | 页面 appear / disappear 时按 name 派发任务 | 页面钩子失效，进页面不再提前拉起 |
| 业务拉起 | `requireTask('Xxx')` | 运行时按 name 查任务并触发 | 调用方取不到任务，拉起失败 |
| 可观测性 | hitrace / hilog | 打点以 name 命名，trace 按 name 过滤定位 | 冷启动分析无法定位任务，历史数据无法对比 |

## 1. 依赖调度

```kotlin
override fun dependencies(): List<String> = listOf("KSwitch", "Network")
```

框架扫描全部任务的 `dependencies()`，以 name 为节点、依赖为边建图，据此决定谁先执行、哪些可并行。name 是图的节点标识，一旦变化，所有指向它的依赖边都会落空。

## 2. 页面绑定

```kotlin
override fun relatePageCodes(): List<String> = listOf("CHAT")
```

`relatePageCodes` 在框架侧登记「页面 → 任务」映射。页面 appear / disappear 时，框架按 name 找到对应任务并派发 `onRequired` / 页面回调。这是「进页面提前拉起」的实现基础。

## 3. 业务拉起

```kotlin
StartupTaskManager.requireTask("Growth")?.doInit()
```

任何业务方都可以按 name 主动拉起某个任务。`requireTask` 的入参就是 name，返回该任务的实例；name 不存在则拿不到任务。

## 4. 可观测性

任务的选择、执行与 init 耗时均以 name 打点（hitrace / hilog）。冷启动 trace 中按 name 过滤，即可看到单个任务的起止与耗时；改名会让新旧数据无法对齐。

## 对本次 V2 改造的约束

本次 7 个任务的 V2 版本保持 `name()` 与 V1 完全一致，上述四条链路**零迁移**：依赖图不变、页面绑定不变、`requireTask` 调用方不改、trace 打点名不变。

补充一点：本次新增的云控配置 `harmonyStartupTaskSwitch` 同样以任务名为 key 指定目标实现，因此 name 实际承担了第五处索引作用——这也是 V1/V2 必须同名的直接原因：灰度切换只换实现，不换身份。

## 互链

- [修改代码说明](04-修改代码说明.md)：本次 V2 改造的总体说明（7 任务 + 云推开关）
- [启动任务 V2 改造说明](startup-task-v2-changes.md)：逐任务的 V1→V2 实现细节
- [模块后移方法论](03-模块后移方法论.md)：lazy import / 延时机 / 降 needWait 的组合打法
