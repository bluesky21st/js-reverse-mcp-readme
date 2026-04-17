# js-reverse-mcp 方法、入参与使用说明整理

仓库：`zhizhuodemao/js-reverse-mcp`

这是一份面向实际使用的整理版文档，重点包含：

- 所有工具方法总览
- 每个方法的入参
- 每个入参的含义与注意事项
- 适合逆向分析时的典型使用顺序
- 这个项目相比普通浏览器 MCP 需要特别注意的地方

---

## 1. 项目定位

`js-reverse-mcp` 是一个偏 **JavaScript 逆向分析** 场景的 MCP Server，不只是普通浏览器自动化工具。

它的核心能力主要集中在：

- 页面与 frame 切换
- 脚本枚举与源码提取
- 脚本内容搜索
- 文本断点与 XHR 断点
- 暂停状态下查看调用栈、作用域变量
- 单步调试
- 函数追踪（trace）
- 请求发起者回溯
- WebSocket 消息分析
- 页面注入与运行前 hook
- 控制台日志与脚本执行

这个仓库更适合下面这类任务：

- 找某个签名函数、加密函数在哪个脚本里
- 给某段代码下断点，观察入参和返回值
- 追踪某个 API 请求到底是谁发起的
- 观察 WebSocket 的收发内容与分组模式
- 在页面加载前对关键对象进行 hook

---

## 2. 全部方法总览

一共 23 个工具方法：

### 页面与导航

1. `select_page`
2. `new_page`
3. `navigate_page`
4. `select_frame`
5. `take_screenshot`

### 脚本分析

6. `list_scripts`
7. `get_script_source`
8. `save_script_source`
9. `search_in_sources`

### 断点与执行控制

10. `set_breakpoint_on_text`
11. `break_on_xhr`
12. `remove_breakpoint`
13. `list_breakpoints`
14. `get_paused_info`
15. `pause_or_resume`
16. `step`

### 追踪与注入

17. `trace_function`
18. `inject_before_load`

### 网络与 WebSocket

19. `list_network_requests`
20. `get_request_initiator`
21. `get_websocket_messages`

### 脚本执行与控制台

22. `evaluate_script`
23. `list_console_messages`

---

## 3. 方法逐项整理

---

## 3.1 `select_page`

### 作用

- 列出当前浏览器的所有页面
- 或切换当前 MCP 的活动页面上下文

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `pageIdx` | `number` | 否 | 页面索引。省略时只列出页面；传入时切换到对应页面 |

### 说明

- 后续很多工具都依赖“当前选中的页面”
- 如果没有先选页面，调试类工具可能会报错

---

## 3.2 `new_page`

### 作用

- 新建一个页面并导航到指定 URL
- 等待到 `DOMContentLoaded`

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `url` | `string` | 是 | 要打开的网址 |
| `timeout` | `number` | 否 | 超时时间，单位毫秒。默认 10000 左右；传 `0` 或小于等于 `0` 通常会回退为默认值 |

### 说明

- 适合从零开始建立分析环境
- 默认不是等整页所有资源都完全加载，而是 DOM 可用后即返回

---

## 3.3 `navigate_page`

### 作用

对当前页面执行导航动作：

- 跳转 URL
- 后退
- 前进
- 刷新

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `type` | `'url' \| 'back' \| 'forward' \| 'reload'` | 否 | 导航类型 |
| `url` | `string` | 否 | 当 `type='url'` 时使用 |
| `ignoreCache` | `boolean` | 否 | 刷新时是否忽略缓存 |
| `timeout` | `number` | 否 | 超时时间，单位毫秒 |

### 说明

- 页面导航后，旧的 `scriptId` 往往会失效
- 脚本 URL 比 `scriptId` 更稳定，后续分析优先记 URL
- 部分断点会尝试保留或恢复

---

## 3.4 `select_frame`

### 作用

- 列出当前页面的 frame / iframe
- 切换当前执行上下文到某个 frame

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `frameIdx` | `number` | 否 | frame 索引，`0` 一般是主 frame |

### 说明

- 如果目标逻辑在 iframe 里，必须先切到对应 frame
- 会影响 `evaluate_script` 等工具的执行上下文

---

## 3.5 `take_screenshot`

### 作用

- 截取当前页面截图
- 可返回结果，也可保存为文件

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `format` | `'png' \| 'jpeg'` | 否 | 截图格式，默认通常是 `png` |
| `quality` | `number` | 否 | JPEG 质量，`0-100`，PNG 时通常无效 |
| `fullPage` | `boolean` | 否 | 是否截取整页 |
| `filePath` | `string` | 否 | 保存路径 |

### 说明

- 调试页面状态、验证 hook 是否生效时有用
- 若不传 `filePath`，一般直接由工具返回结果

---

## 3.6 `list_scripts`

### 作用

列出当前页面已加载的脚本。

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `filter` | `string` | 否 | 按脚本 URL 做模糊过滤 |

### 返回内容通常包括

- `scriptId`
- `url`
- source map 相关信息

### 说明

- 这是脚本分析的入口工具之一
- 如果知道脚本 URL 的部分关键字，先过滤会更高效

---

## 3.7 `get_script_source`

### 作用

读取脚本源码片段。

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `url` | `string` | 否 | 脚本 URL，推荐优先使用 |
| `scriptId` | `string` | 否 | 来自 `list_scripts` 的脚本 ID |
| `startLine` | `number` | 否 | 起始行号，通常 1-based |
| `endLine` | `number` | 否 | 结束行号，通常 1-based |
| `offset` | `number` | 否 | 字符偏移，通常 0-based |
| `length` | `number` | 否 | 从 `offset` 开始取多少字符 |

### 说明

- **必须**传“行范围”或“偏移范围”其中一种，不适合直接读整份大脚本
- `startLine/endLine` 适合正常多行源码
- `offset/length` 更适合单行压缩代码
- 页面一导航，`scriptId` 可能就失效，所以优先推荐用 `url`

---

## 3.8 `save_script_source`

### 作用

把完整脚本源码保存到本地文件。

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `url` | `string` | 否 | 脚本 URL，推荐 |
| `scriptId` | `string` | 否 | 脚本 ID |
| `filePath` | `string` | 是 | 保存到本地的路径 |

### 说明

- 适合超大脚本离线分析
- 对压缩 JS、大型 bundle 很有用
- 同样建议优先使用 `url`，稳定性更好

---

## 3.9 `search_in_sources`

### 作用

在所有已加载脚本中搜索字符串或正则。

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `query` | `string` | 是 | 搜索关键字或正则表达式 |
| `caseSensitive` | `boolean` | 否 | 是否区分大小写，默认通常为 `false` |
| `isRegex` | `boolean` | 否 | 是否把 `query` 当作正则 |
| `maxResults` | `number` | 否 | 最多返回多少条结果，默认通常约为 `30` |
| `maxLineLength` | `number` | 否 | 单条匹配结果显示的最大行长度 |
| `excludeMinified` | `boolean` | 否 | 是否排除压缩脚本，默认通常为 `true` |
| `urlFilter` | `string` | 否 | 仅搜索 URL 匹配的脚本 |

### 说明

- 适合先搜：函数名、关键字段名、API 路径、加密字段、关键字符串
- 搜到后，再配合 `get_script_source` 看上下文
- 如果怀疑关键逻辑在压缩代码里，可以把 `excludeMinified` 关掉

---

## 3.10 `set_breakpoint_on_text`

### 作用

根据代码文本搜索结果自动下断点。

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `text` | `string` | 是 | 要定位并下断点的代码文本 |
| `urlFilter` | `string` | 否 | 只在指定 URL 的脚本中搜索 |
| `occurrence` | `number` | 否 | 第几次出现，默认通常为 `1` |
| `condition` | `string` | 否 | 条件断点表达式 |

### 说明

- 非常适合压缩代码场景
- 不一定要先知道准确行号，只要能定位到文本即可
- 可用于签名函数、关键字段赋值点、请求参数拼接点等位置

---

## 3.11 `break_on_xhr`

### 作用

对 XHR / Fetch 请求按 URL 模式下断点。

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `url` | `string` | 是 | 请求 URL 的匹配字符串 |

### 说明

- 适合“先锁定接口，再反推谁在调用”
- 请求一命中就会暂停，可再用 `get_paused_info` 看调用栈

---

## 3.12 `remove_breakpoint`

### 作用

移除断点。

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `breakpointId` | `string` | 否 | 代码断点 ID |
| `url` | `string` | 否 | XHR 断点对应的 URL 模式 |

### 说明

- 传 `breakpointId`：删除指定代码断点
- 传 `url`：删除指定 XHR 断点
- 两个都不传：通常表示删除全部断点
- 如果当前正暂停，工具可能会自动恢复执行

---

## 3.13 `list_breakpoints`

### 作用

列出当前所有活动断点。

### 入参

无。

### 说明

- 用来确认断点有没有下上
- 某些断点会在 reload 或导航后被恢复

---

## 3.14 `get_paused_info`

### 作用

获取当前断点命中后的暂停上下文。

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `includeScopes` | `boolean` | 否 | 是否包含作用域变量，默认通常为 `true` |
| `maxScopeDepth` | `number` | 否 | 作用域展开深度 |
| `frameIndex` | `number` | 否 | 选择哪一层调用栈帧 |

### 返回信息通常包括

- 命中的断点信息
- 当前执行位置
- 调用栈
- 作用域变量

### 说明

- 这是断点分析最关键的工具之一
- `frameIndex=0` 一般是当前执行帧
- 如果想看闭包变量或更外层作用域，可以调大 `maxScopeDepth`

---

## 3.15 `pause_or_resume`

### 作用

切换执行状态：

- 正在运行时，发起暂停
- 正在暂停时，恢复执行

### 入参

无。

### 说明

- 简单粗暴地中断当前 JS 执行时很有用
- 但在复杂页面上，未必总能停在最有价值的位置

---

## 3.16 `step`

### 作用

单步执行。

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `direction` | `'over' \| 'into' \| 'out'` | 是 | 单步方向 |

### 方向含义

- `over`：单步跳过
- `into`：单步进入
- `out`：单步跳出

### 说明

- 仅在当前已暂停时可用
- 配合 `get_paused_info` 形成完整调试闭环

---

## 3.17 `trace_function`

### 作用

对指定函数做追踪，通常通过 logpoint 或条件断点记录调用情况。

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `functionName` | `string` | 是 | 要追踪的函数名 |
| `urlFilter` | `string` | 否 | 只在指定脚本 URL 范围内搜索 |
| `logArgs` | `boolean` | 否 | 是否记录函数参数，默认通常为 `true` |
| `logThis` | `boolean` | 否 | 是否记录 `this` |
| `pause` | `boolean` | 否 | 是否命中时暂停，默认通常为 `false` |
| `traceId` | `string` | 否 | 自定义 trace 标识，方便区分不同追踪 |

### 说明

- 很适合“我知道函数名，但不想每次真的停住”这种场景
- 默认更偏向记录日志，不一定触发真实暂停
- 追踪结果通常会写到 console，后续需要配合 `list_console_messages` 看日志

---

## 3.18 `inject_before_load`

### 作用

在页面脚本运行前注入 JS。

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `script` | `string` | 否 | 要注入的脚本 |
| `identifier` | `string` | 否 | 已注入脚本的标识符，也可用于删除已注入内容 |

### 说明

- `script` 和 `identifier` 至少应提供一个
- 注入成功后通常会返回 identifier
- 后续可通过 identifier 移除注入
- 非常适合做：
  - 提前 hook 全局变量
  - hook setter / getter
  - hook 签名对象初始化
  - hook 某个挂到 `window` 的关键函数

---

## 3.19 `list_network_requests`

### 作用

列出网络请求，或查看单个请求详情。

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `reqid` | `number` | 否 | 指定某个请求 ID 查看详情 |
| `pageSize` | `number` | 否 | 每页返回多少条 |
| `pageIdx` | `number` | 否 | 页码，通常 0-based |
| `resourceTypes` | `string[]` | 否 | 按资源类型过滤 |
| `urlFilter` | `string` | 否 | 按 URL 子串过滤 |
| `includePreservedRequests` | `boolean` | 否 | 是否包含最近几次导航保留的请求 |

### 常见 `resourceTypes`

- `document`
- `stylesheet`
- `image`
- `media`
- `font`
- `script`
- `xhr`
- `fetch`
- `websocket`
- `manifest`
- `preflight`
- `other`

### 说明

- 适合先筛选接口请求，再回头分析调用链
- `reqid` 往往可与 `get_request_initiator` 联动使用

---

## 3.20 `get_request_initiator`

### 作用

根据请求 ID 回溯请求是谁发起的。

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `requestId` | `number` | 是 | 来自 `list_network_requests` 的请求 ID |

### 返回信息通常包括

- initiator 类型
- 触发该请求的脚本 URL
- 行号、列号
- 调用栈
- 某些情况下的 async parent stack

### 说明

- 很适合定位：
  - 哪个函数真正发起了 API 请求
  - 哪段逻辑开始组装参数
  - 哪个脚本触发了目标请求

---

## 3.21 `get_websocket_messages`

### 作用

- 列出 WebSocket 连接
- 查看指定连接的消息
- 分析消息模式并分组
- 查看某一帧详情

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `wsid` | `number` | 否 | WebSocket 连接 ID；不传时通常列出所有连接 |
| `analyze` | `boolean` | 否 | 是否分析消息模式并自动分组 |
| `frameIndex` | `number` | 否 | 查看某一帧详情，通常 0-based |
| `direction` | `'sent' \| 'received'` | 否 | 只看发送或接收方向 |
| `groupId` | `string` | 否 | 只查看某一组消息 |
| `pageSize` | `number` | 否 | 分页大小 |
| `pageIdx` | `number` | 否 | 页码 |
| `show_content` | `boolean` | 否 | 是否显示完整消息内容 |
| `urlFilter` | `string` | 否 | 仅在列连接模式时按 URL 过滤 |
| `includePreservedConnections` | `boolean` | 否 | 是否包含最近几次导航保留的连接 |

### 说明

- 如果只是先找连接，不传 `wsid`
- 如果想分析协议模式，可先 `analyze=true`
- 如果消息很多、且包含二进制帧，建议先不开 `show_content`

---

## 3.22 `evaluate_script`

### 作用

在当前页面执行一段 JS 函数，并返回 JSON 可序列化结果。

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `function` | `string` | 是 | 要执行的 JS 函数字符串 |
| `mainWorld` | `boolean` | 否 | 是否在页面主世界执行 |
| `frameIndex` | `number` | 否 | 当暂停时指定在哪个调用帧中求值 |

### 说明

- 例子：
  - `() => document.title`
  - `() => window.someVar`
  - `async () => { ... }`
- 默认更偏隔离世界执行
- 如果你要访问页面自身定义的全局变量，比如 `window.xxx`，常常需要 `mainWorld=true`
- 当页面处于断点暂停状态时，这个工具还能直接在当前 call frame 里求值，非常适合看局部变量或临时执行表达式

---

## 3.23 `list_console_messages`

### 作用

列出页面控制台消息，或查看某一条详细消息。

### 入参

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `msgid` | `number` | 否 | 查看指定消息详情 |
| `pageSize` | `number` | 否 | 每页多少条 |
| `pageIdx` | `number` | 否 | 页码 |
| `types` | `string[]` | 否 | 按消息类型过滤 |
| `includePreservedMessages` | `boolean` | 否 | 是否包含最近几次导航保留的消息 |

### 常见 `types`

- `log`
- `debug`
- `info`
- `error`
- `warn`
- `trace`
- `table`
- `assert`
- `verbose`
- `issue`

### 说明

- `trace_function` 的日志一般会出现在这里
- 排查注入脚本、hook 代码是否生效，也常靠它

---

## 4. 使用时最需要注意的地方

## 4.1 `scriptId` 不稳定，优先记 `url`

这是这个项目里非常关键的一点。

- 页面刷新、跳转、前进后退以后
- 原先拿到的 `scriptId` 可能会失效

所以在这些工具里，优先推荐使用脚本 `url`：

- `get_script_source`
- `save_script_source`
- 与脚本定位相关的其他分析流程

---

## 4.2 调试类工具通常要求先有当前页面

像下面这些工具，通常都要求：

- 已经选中某个页面
- 某些情况下 debugger 已经可用

典型包括：

- `list_scripts`
- `set_breakpoint_on_text`
- `get_paused_info`
- `step`
- `trace_function`
- `evaluate_script`

所以建议顺序通常是：

1. `new_page` 或 `select_page`
2. 再做脚本分析或断点调试

---

## 4.3 压缩代码场景优先用“文本定位”而不是“行号定位”

对现代站点来说，很多核心逻辑都在压缩 bundle 里。

此时更推荐：

- `search_in_sources`
- `set_breakpoint_on_text`
- `get_script_source(offset/length)`

而不是指望按普通源码那样“第几行第几列”定位。

---

## 4.4 `trace_function` 更像“轻量跟踪”，不一定总是强制暂停

`trace_function` 的价值在于：

- 先观察谁在调用目标函数
- 先看入参是什么
- 不一定打断页面执行流程

如果想真正停下来深入看上下文，再改用：

- `set_breakpoint_on_text`
- 或给 trace 配 `pause=true`

---

## 4.5 `inject_before_load` 很适合抢在页面初始化前做 hook

很多关键对象只在页面早期初始化一次。

例如：

- 页面刚启动时把签名函数挂到 `window`
- 某个 getter/setter 只在初始化阶段触发
- 某个加密对象生成后马上被闭包引用

这种情况下，普通的“页面加载完成后再 evaluate”就太晚了。

要优先考虑：

- `inject_before_load`
- 然后再 `navigate_page reload`

---

## 4.6 `evaluate_script` 的 `mainWorld` 很关键

默认执行环境更偏隔离上下文。

如果你发现：

- `document` 能访问
- 但 `window.xxx` 拿不到
- 或页面自己定义的全局对象访问不到

那就要考虑：

- `mainWorld=true`

但也要注意：

- 返回值必须能 JSON 序列化
- 某些模式下更适合同步函数返回简单对象

---

## 4.7 这个仓库不适合直接在敏感账号页面乱用

因为它本质上是把浏览器内容暴露给 MCP 客户端分析。

所以：

- 不建议直接在高敏感账号页面上长期挂着
- 不建议在含真实隐私数据的页面上随意做抓取与注入
- 使用前最好明确测试环境与正式环境的边界

---

## 5. 推荐的逆向分析流程

下面是比较实用的一套流程。

### 场景一：找某个签名函数在哪

1. `new_page`
2. `list_scripts`
3. `search_in_sources(query='sign' 或关键字段)`
4. `get_script_source`
5. `trace_function` 或 `set_breakpoint_on_text`
6. `list_console_messages` / `get_paused_info`

---

### 场景二：知道某个接口，想找是谁发起的

1. `new_page`
2. `list_network_requests(resourceTypes=['xhr','fetch'])`
3. 找到目标请求的 `reqid`
4. `get_request_initiator(requestId=...)`
5. 再回头 `get_script_source` / `set_breakpoint_on_text`

---

### 场景三：接口发送前想看参数是怎么拼的

1. `break_on_xhr(url='目标接口关键字')`
2. 触发页面操作
3. 命中后 `get_paused_info`
4. `step(direction='into')` 或 `step(direction='over')`
5. 配合 `evaluate_script` 看局部变量

---

### 场景四：目标函数初始化太早，普通方式抓不到

1. `inject_before_load(script='hook代码')`
2. `navigate_page(type='reload')`
3. `list_console_messages`
4. 必要时配合 `trace_function` / `set_breakpoint_on_text`

---

### 场景五：WebSocket 协议分析

1. `new_page`
2. `get_websocket_messages()` 先列连接
3. 选定 `wsid`
4. `get_websocket_messages(wsid=..., analyze=true)`
5. 需要时再指定 `groupId`、`direction`、`frameIndex`

---

## 6. 方法速查表

| 方法名 | 核心用途 | 最常用入参 |
|---|---|---|
| `select_page` | 切页面 | `pageIdx` |
| `new_page` | 新开页面并跳转 | `url`, `timeout` |
| `navigate_page` | 跳转/刷新/后退 | `type`, `url`, `ignoreCache`, `timeout` |
| `select_frame` | 切 iframe | `frameIdx` |
| `take_screenshot` | 截图 | `format`, `fullPage`, `filePath` |
| `list_scripts` | 列脚本 | `filter` |
| `get_script_source` | 取源码片段 | `url`, `scriptId`, `startLine/endLine`, `offset/length` |
| `save_script_source` | 保存完整源码 | `url`, `scriptId`, `filePath` |
| `search_in_sources` | 脚本搜索 | `query`, `isRegex`, `urlFilter` |
| `set_breakpoint_on_text` | 文本断点 | `text`, `urlFilter`, `occurrence`, `condition` |
| `break_on_xhr` | 请求断点 | `url` |
| `remove_breakpoint` | 删除断点 | `breakpointId`, `url` |
| `list_breakpoints` | 看当前断点 | 无 |
| `get_paused_info` | 看暂停上下文 | `includeScopes`, `maxScopeDepth`, `frameIndex` |
| `pause_or_resume` | 暂停/恢复 | 无 |
| `step` | 单步执行 | `direction` |
| `trace_function` | 函数追踪 | `functionName`, `urlFilter`, `logArgs`, `pause` |
| `inject_before_load` | 页面前注入 | `script`, `identifier` |
| `list_network_requests` | 请求列表 | `reqid`, `resourceTypes`, `urlFilter` |
| `get_request_initiator` | 请求调用链回溯 | `requestId` |
| `get_websocket_messages` | WS 分析 | `wsid`, `analyze`, `direction`, `groupId` |
| `evaluate_script` | 执行 JS | `function`, `mainWorld`, `frameIndex` |
| `list_console_messages` | 看 console | `msgid`, `types`, `pageSize` |

---

## 7. 最后总结

如果只记住这个项目的核心思路，可以记下面这几条：

1. 它不是普通浏览器自动化 MCP，而是更偏 **JS 逆向调试工具**。  
2. 真正常用的核心链路通常是：  
   `list_scripts -> search_in_sources -> get_script_source -> set_breakpoint_on_text / trace_function -> get_paused_info / evaluate_script`
3. 页面导航后，**优先依赖脚本 URL，不要过度依赖 scriptId**。  
4. 对压缩代码，优先用“文本搜索 + 文本断点 + offset/length 取源码”。  
5. 对初始化很早的逻辑，优先考虑 `inject_before_load`。  
6. 对请求分析，重点组合是：  
   `list_network_requests + get_request_initiator + break_on_xhr`  
7. 对 WebSocket 分析，重点组合是：  
   `get_websocket_messages(wsid, analyze, groupId, frameIndex)`

