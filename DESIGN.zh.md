# 通用嵌入式 L-Expr DSL 设计概要（启发式指南）

> **定位**：一套**纯函数、确定性、无宏、易读易分析**的嵌入式 L-Expression DSL 设计思路。  
> 适用于配置编译、规则编排、结构化内容描述、工作流定义或脚本沙箱等各类宿主项目，用于统一承载“结构化数据”与“轻量可复用的组合逻辑”。

---

## 1. 核心气质：为什么长这样？

- **L-Expr 骨架 + 现代数据字面量**：逻辑与声明用统一的括号表单 `(head ...)` 表达，数据用 `[...]`（列表）、`{...}`（映射）和 `k => v`（一等键值对）表达——既有 Lisp 语法规整、易于解析和格式化的优点，又彻底消除了 `(list ...)` / `(record ...)` 的阅读噪音。
- **无宏实用主义**：不引入复杂的用户宏系统，而是把最常用的 20% 表达力（管道、展开、推导式、解构、空安全、默认参数）直接固化为少量正交语法，换取极低的宿主实现成本与 100% 静态可分析性。
- **纯表达式与安全沙箱**：无全局可变状态、无任意外部 I/O、默认自顶向下顺序绑定（天然无环），所有模块读取由宿主注入，并可轻松加上步数/深度上限与取消令牌。

---

## 2. 语法与表达力亮点

### ① 友好集合与换行免逗号
列表 `[...]`、映射 `{...}`、`for` 子句与解构模式共用同一套分隔直觉：**同行用逗号，换行免逗号，允许尾逗号**；且行首以 `.` / `.?` / `|` / `=>` 开头会自动续接上一项。

```lisp
[
  "基础条目"
  "扩展条目"
  ..(when include-extra ["附加说明"])
]
```

### ② 一等键值对 `a => b`（`Pair`）与展开 `..`
- `a => b` 构造独立于 2 元列表的一等 `Pair`（优先级最低、不可链式），适合表达关联、条目映射或带标签配对，并支持对称解构 `k => v`。
- `..` 展开支持列表与映射（映射展开可吃 `Map`、`Pair`、`List<Pair>`）；**`..nil` 静默展开为 0 项**，配合 `..(when ...)` / `..(for ...)` 做条件拼接极其自然。
- 映射支持同名简写 `{:name, :role}`（等价 `{:name => name, :role => role}`），并支持表达式动态键 `{key-expr => val}`。

### ③ 符合直觉的四级优先级与读写流
从紧到松仅 4 层，无分组括号（`(f)` 始终表示调用）：

1. **原子与字面量**：文本、数字、布尔、`nil`、`:keyword`、`#scheme:target`、`(...)`、`[...]`、`{...}`
2. **后缀包装 `.` / `.?`**（左结合）：统一属性访问 `doc.:title`、下标 `xs.[0]`、方法式调用 `text.(trim)`
3. **管道 `|`**（左结合）：将左侧结果自然流向右侧；默认注入第 0 参数，也可用单个 `_` 指定槽位
4. **键值对 `=>`**（非结合）：连接键与值

### ④ 严格布尔 + `nil` 专用安全体系
- **不做隐式真值转换**：`if` / `when` / `cond` / `and` / `or` 只认 `true` 与 `false`，避免空字符串、空列表或 `0` 误判。
- **专治空值的两把小刀**：
  - `(?? a b c)`：严格短路，**仅跳过 `nil`**，支持管道 `val | (?? "默认值")`。
  - `.?` 安全导航：`item.?:alias`、`list.?[0]`、`val.?(format-tag)` 在遇到 `nil`、缺键或越界时短路返回 `nil`（但对明显类型错误仍报错，防止静默吞 Bug）。

### ⑤ 无宏控制流、推导式与对称解构
- **基础控制**：`(do ...)` 块（末尾表达式即返回值）、`(if c a b)`、`(when c ...)`（不满足返 `nil`）、`(cond (case c ...) (else ...))`、`(ensure cond msg)` 断言。
- **推导式 `(for [...])`**：支持多层 `pat :in seq`（统一遍历 List 与有序 Map）、中间绑定 `:let pat expr` 与过滤 `:when cond`，直接收集结果列表。
- **函数与解构默认值**：匿名与命名函数统一用 `fn`；支持后置惰性默认参数 `(fn f (a opts = {}) ...)`；Map 解构 `{:title = "未命名", :mode => m = :default, ..rest}` 中，**默认值仅在缺键时触发，显式写 `{:title => nil}` 保留 `nil`**。

### ⑥ 可选闭合标签：治好括号嵌套焦虑
任何具名多行表单都支持可选闭合标签与标注，格式化器可自动为多行块补齐，长文档一目了然：

```lisp
(fn@main build-summary (entry)
  ...
/fn@main)
```

---

## 3. 三个关键语义边界

| 边界 | 约定 | 带来的好处 |
|---|---|---|
| **`:keyword` vs `"string"`** | 严格区分，互不相等；`:keyword` 同时是 1 参属性访问器 | 结构字段/枚举标签（`:draft`）与真实文本内容（`"draft"`）永不混淆 |
| **`Module` vs `Map`** | `(import ... as alias)` 强制别名，`alias/fn` 专用于模块成员 | 工具命名空间与业务数据完全隔离，静态跳转和重命名零歧义 |
| **纯库 vs 宿主文档** | 纯库文件只能定义并 `export` 函数/常量；宿主文档承载业务声明 | 复用逻辑保持纯净无副作用，业务文件专注声明实体与规则 |

> **注释习惯**：`;` 普通注释、`;;` 紧贴顶层项作文档注释（可供 Hover 提示）、`#{ ... }` 可嵌套块注释。

---

## 4. 宿主嵌入的 4 个核心扩展点

语言内核只保留极简数据值（`Nil`/`Bool`/`Number`/`String`/`Keyword`/`List`/`Map`/`Pair`/`Module`/`Function`）与常用集合/文本/逻辑原语，宿主通过 4 个插槽即可快速定制出领域语言：

1. **类型化标签协议 `#scheme:target`（最具表现力的扩展点）**  
   词法统一写成 `#scheme:name` 或 `#scheme:"含空格或路径"`，由宿主按三类角色注册：
   - **模块路由**：如 `#core:std`、`#file:"common.lib"`。
   - **编译期字面量 / 枚举**：如 `#status:draft`、`#level:warn`、`#color:39c5bb`，解析期即校验拼写并支持补全。
   - **实体引用**：如 `#entity:alpha`、`#group:core`、`#rule:fallback`，可绑定允许的目标类型，天然获得“悬停预览、定义跳转、缺失引用报错、全项目安全重命名”。
2. **宿主顶层声明 `(define-<kind> id ...)` / `(override-<kind> id ...)`**  
   宿主按业务定义顶层声明关键字（禁止嵌套在普通表达式内），并用统一的闭世界 `Map` 解码器校验允许字段（将显式 `=> nil` 统一视作缺省，必要时区分“显式清空”与“未填写”）。
3. **领域内建函数与不透明对象**  
   通过统一的“单一事实源注册表（Catalogue）”登记宿主函数、签名与摘要，同时驱动求值、参数个数检查与编辑器补全；复杂宿主对象（如模板句柄、查询视图、图节点）作为不透明值透传即可。
4. **按需演进的工具链**
   - **最小起步版**：词法/解析 + 静态作用域 + 解释器 + 内存/磁盘快照加载器，即可跑通全部脚本与配置。
   - **进阶体验版**：按需叠加 ① **幂等格式化器**（自动排布多行闭合标签与集合换行）、② **零求值静态分析**（无须执行脚本即可检查未定义引用、参数个数、未使用绑定，并支持安全重命名——重命名 `{:alias}` 时自动展开为 `{:alias => new-name}` 以保持键名不变）、③ **可中断观测/监视求值**。

---

## 5. 启发式综合示例

下面展示宿主注册了 `#entity:`、`#group:`、`#status:`、`#tag:` 等标签与 `define-entity` / `define-bundle` 顶层声明后的典型写法：

```lisp
;; common.lib — 纯库模块：封装复用的过滤与文本拼接辅助
(fn format-field (label text)
  (when (not (== text nil))
    (join [label, text] ": ")
  /when)
/fn)

(fn collect-members (members opts = {})
  (let {:exclude = []} opts)
  (for [
    id => role :in members
    :when (not (any exclude (fn (x) (== x id))))
  ]
    {:id => id, :role => role}
  /for)
/fn)

(export format-field collect-members)
```

```lisp
;; main.dsl — 宿主声明文档：实体与组合配置
(import #file:"common.lib" as c)

(def enable-extra true)

(define-entity "alpha" {
  :label => "Alpha"
  :flags => [:verified, :indexed]
  :links => {
    #entity:beta => :depends-on
    #entity:gamma => :related
  }
})

(define-bundle "release-01" {
  :title => "Release 01"
  :group => #group:core
  :status => #status:ready
  :owner => #entity:alpha
  :members => (c/collect-members {
    #entity:alpha => :primary
    #entity:beta => :secondary
    #entity:gamma => :archived
  } {:exclude => [#entity:gamma]})
  :steps => [
    "validate inputs"
    "compile outputs"
    ..(when enable-extra ["emit audit log"])
  ]
  :tags => [
    #tag:stable => :required
  ]
  :summary => [
    (c/format-field "Group" "core")
    (c/format-field "Note" (?? nil "default pipeline"))
  ]
    | (filter (fn (s) (not (== s nil))))
    | (join " | ")
    | (c/format-field "Summary" _)
}
/define-bundle)
```
