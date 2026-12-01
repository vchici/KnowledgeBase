# abc 模块与加载机制

只讲机制，不讲优化手段。想直接看怎么改，跳 [模块加载优化](./模块加载优化.md)。

## 一句话结论

ArkTS 的模块加载分「实例化」和「求值」两步，操作对象是 abc 里的模块记录；so 的加载由动态链接器 dlopen 负责，两套机制同构但独立，唯一的交汇点是求值阶段的 native 导入。

## 一、abc 是什么

- `.ets` / `.ts` 是源码，构建时编译成字节码，打包进 `modules.abc`。
- **不是一个源文件对应一个 abc**：通常一个 hap（或一个分包、一个 HSP）产出一份 abc。
- abc 内部按**模块记录（record）** 组织，每条 record 对应一个源模块，按 record 名索引。
- 所以排查时看到的是「模块名 / 源文件路径」，不是 abc 文件名。

## 二、三类 import，两条加载路径

| 写法 | 指向 | 谁负责加载 | 产物 |
| --- | --- | --- | --- |
| `import { fmt } from '../common/utils'` | 业务 ArkTS 模块 | ArkTS 模块加载器 | `modules.abc` 里的 record |
| `import { image } from '@kit.ImageKit'` | SDK 模块 | ArkTS 模块加载器 | 系统侧 abc |
| `import native from 'libentry.so'` | native 模块 | 动态链接器 `dlopen` | `libs/arm64-v8a/*.so` |

只有第三种带 `.so`。前两种在源码里看不到文件，因为已经编进 abc 了。

## 三、实例化与求值

| 阶段 | 做什么 | 有没有副作用 |
| --- | --- | --- |
| 实例化（链接） | 建模块记录、把 import/export 名字连到槽位、分配变量槽；函数声明此时拿到函数对象 | 没有，一条顶层语句都不执行 |
| 求值 | 深度优先、后序遍历依赖，执行顶层代码，给 `let`/`const` 赋值 | 有，所有顶层副作用都在这 |

注意别把实例化等同于「建依赖图」：依赖图（谁 import 谁、求值顺序）在图构建阶段就已确定，只有一张；实例化是拿着这张图，逐个模块把绑定接好、分配槽位，它不改变图的形状。trace 上两者常被合并进同一个加载 span，看起来像一步。

两条硬约束：

1. **一个模块最多求值一次**，之后所有 import 方共享结果。
2. 依赖先于依赖者求值，所以循环依赖里读到的是「未初始化」（`xxx is not initialized`）。

```ets
// a.ets
import { b } from './b';
export const a = 1;
console.log('A 求值');

// b.ets
export const b = 2;
console.log('B 求值');
```

| 时刻 | 谁在动 | `a` | `b` |
| --- | --- | --- | --- |
| 实例化 | 建 record，连绑定 | 槽存在，未初始化 | 槽存在，未初始化 |
| 求值 b | 执行 b 顶层 | 仍未初始化 | `b = 2` 完成 |
| 求值 a | 执行 a 顶层 | `a = 1` 完成 | 已完成 |

## 四、Evaluate span 到底覆盖什么

`sourceTextModule:Evaluate` 带 `entryPoint:xxx/KwaiAbilityStage` 时：

- `entryPoint` 是**这次求值的入口模块记录名**，不是「这个 ets 里所有 import 的清单」。
- 求值按依赖图深度优先、后序递归，所以这条 span 覆盖「入口模块 + 它可达的整个子图」的实例化与求值。
- 其中触发的 `requireNapi → dlopen` 也包含在内。
- 子模块的 Evaluate 可能显示为嵌套 span，也可能被合并，取决于版本与抓取配置；只有一条大 span 不代表只有一个模块。

**span 时长 = 入口模块及所有可达依赖的「加载 + 实例化 + 求值」总和。**

## 五、abc 与 so：两层同构的加载器

| 环节 | `.so`（dlopen） | `.abc`（import） |
| --- | --- | --- |
| 建结构、连绑定 | mmap 段 + 重定位（符号名连到地址） | 实例化（建 record、连 import/export 槽） |
| 执行初始化 | `init_array` 构造函数 | 求值（执行顶层代码） |
| 延迟执行 | `RTLD_LAZY`：首次调用才重定位 | `lazy import`：首次访问符号才求值 |
| 只做一次 | 引用计数，已加载不再重定位 | 模块只求值一次 |
| 串行瓶颈 | 链接器全局锁（加载与重定位串行） | 无反：依赖图由业务代码决定 |
| 打点归属 | 执行 dlopen 的线程 | 执行求值的 VM 线程 |

唯一交汇点：

```
abc 实例化 → abc 求值 → 遇到 native 导入 → requireNapi → dlopen(so)
```

所以 so 的加载是**嵌套在 abc 求值内部**的，trace 上表现为父子 span。

### 由此推出三条结论

1. ArkTS 的 `lazy import` 能连带推迟 dlopen（native 导入语句在被延迟的那个模块里）。
2. 但管理不了「别人先加载」：别的模块或别的 so 的 `DT_NEEDED` 一旦拉起它，引用计数已大于 0。
3. `DT_NEEDED` 是 so 内部的构建期依赖链，和 ets 的 import 是两套东西，lazy 只能改触发时机，改不了链的规模。

## 六、lazy import 失效的六条

| 情况 | 原因 |
| --- | --- |
| 首次使用发生在模块顶层 | `const x = fmt()`、静态属性、`extends`，读取时仍在求值阶段内 |
| 用在必须编译期确定的位置 | 类型注解、装饰器参数、`const enum` |
| 同一模块还有别的静态 import 边 | 模块只求值一次，别的边先触发等于全量 |
| 纯副作用 import | `import './polyfill'` 没有绑定可延迟 |
| 整体使用命名空间 | `import * as ns`，依赖条件不足 |
| barrel + `export *` | 延迟的是整个子图，触发时仍全量求值（延迟≠裁剪） |

## 七、trace 上的空白段怎么判

Evaluate 下面的空白段不是「没执行」，而是「执行了但没埋点」。看 thread_state 定性：

| thread_state | 说明 |
| --- | --- |
| Running 却空白 | CPU 在跑无埋点代码：循环、Map 构造、正则编译 |
| Sleeping | 等锁（dl 锁、VM 锁）或等 IO |
| D（不可中断） | 等磁盘，多为缺页读 abc/so |
| 主线程无记录且 GC track 活跃 | STW GC 暂停 |

对应四类真实耗时：**缺页 IO、实例化、顶层求值、附加开销（dlopen / JIT / GC）**。

## 相关

- 优化手段（删 / 拆 / 延 / 移）与预加载时机：[模块加载优化](./模块加载优化.md)
- 内存口径（PSS / Private Dirty / SwapPss）：[04-内存指标PSS](../性能/04-内存指标PSS.md)
