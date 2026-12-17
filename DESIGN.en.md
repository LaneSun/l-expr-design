# General-Purpose Embedded L-Expr DSL — Heuristic Design Overview

> **Purpose**: A **pure, deterministic, macro-free, readable, and statically analyzable** L-expression DSL blueprint.  
> Built for quick embedding into host applications—configuration compilers, rule engines, structured content editors, workflow orchestrators, or sandboxed scripting—unifying structured data and lightweight composable logic.

---

## 1. Core Philosophy: Why This Shape?

- **L-Expr Skeleton + Modern Data Literals**: Logic and declarations use uniform parenthesized forms `(head ...)`, while data uses `[...]` (List), `{...}` (Map), and `k => v` (first-class Pair). This preserves Lisp's clean grammar and trivial formatting while eliminating `(list ...)` / `(record ...)` clutter.
- **Macro-Free Pragmatism**: Instead of a complex user macro system, the highest-leverage 20% of everyday ergonomics—pipes, spreads, comprehensions, destructuring, nil-safety, and default parameters—are built directly into a small orthogonal syntax. Host implementation stays lean, and tooling remains 100% statically analyzable.
- **Pure Expressions & Bounded Sandbox**: No global mutable state, no ambient I/O, and sequential top-down lexical binding (acyclic by default). All module loading is mediated by a host snapshot, with straightforward step/depth budgets and cooperative cancellation.

---

## 2. Signature Syntax & Ergonomics

### 1) Friendly Collections & Newline-Optional Commas
Lists `[...]`, Maps `{...}`, `for` clause lists, and destructuring patterns share one separator rule: **commas on the same line, newlines omit commas, trailing commas allowed**. Leading `.`, `.?`, `|`, or `=>` on a new line automatically continues the previous item.

```lisp
[
  "base item"
  "extended item"
  ..(when include-extra ["extra note"])
]
```

### 2) First-Class Pairs (`a => b`) & Spread (`..`)
- `a => b` constructs a dedicated `Pair` distinct from a 2-element List (lowest precedence, non-associative), ideal for links, key-value entries, and labeled bindings, with symmetric `k => v` destructuring.
- `..` spreads into Lists and Maps (Map spread accepts a `Map`, `Pair`, or `List<Pair>`). **`..nil` silently splices 0 items**, making conditional assembly via `..(when ...)` / `..(for ...)` effortless.
- Maps support punning shorthand `{:name, :role}` (equivalent to `{:name => name, :role => role}`) as well as arbitrary expression keys `{key-expr => val}`.

### 3) Four-Level Precedence & Left-to-Right Flow
Only 4 precedence tiers, with no grouping parentheses (`(f)` is always a call):

1. **Primary**: literals, strings, numbers, bools, `nil`, `:keyword`, `#scheme:target`, `(...)`, `[...]`, `{...}`
2. **Postfix Wrap `.` / `.?`** (left-assoc): unifies field access `doc.:title`, indexing `xs.[0]`, and method-style calls `text.(trim)`
3. **Pipe `|`** (left-assoc): flows left value into right target; injects as arg 0 by default, or substitutes a single `_` slot
4. **Pair `=>`** (non-assoc): connects key and value

### 4) Strict Booleans + Dedicated `nil`-Safety
- **No implicit truthiness**: `if`, `when`, `cond`, `and`, and `or` strictly require `true` / `false`, preventing surprises with `""`, `[]`, or `0`.
- **Two dedicated nil tools**:
  - `(?? a b c)`: strict short-circuiting coalesce that **only skips `nil`**; works in pipes (`val | (?? "fallback")`).
  - `.?` safe navigation: `item.?:alias`, `list.?[0]`, `val.?(format-tag)` short-circuit to `nil` on `nil` receivers, missing keys, or out-of-bounds indices—while still raising errors on clear type mismatches so bugs are not silently swallowed.

### 5) Macro-Free Control Flow, Comprehensions & Destructuring
- **Control forms**: `(do ...)` blocks (final expression is the block value), `(if c a b)`, `(when c ...)` (returns `nil` when false), `(cond (case c ...) (else ...))`, and `(ensure cond msg)` assertions.
- **`(for [...])` comprehensions**: supports nested `pat :in seq` (uniformly iterating Lists and key-ordered Maps), `:let pat expr` bindings, and `:when cond` filters, collecting results into a List.
- **Functions & defaults**: named and anonymous functions share `fn`; trailing lazy default parameters `(fn f (a opts = {}) ...)`; Map destructuring `{:title = "Untitled", :mode => m = :default, ..rest}` where **defaults trigger only when a key is absent—an explicit `{:title => nil}` preserves `nil`**.

### 6) Optional Closing Tags for Deep Blocks
Any named multi-line form supports an optional matching closing tag and head annotations (auto-emitted by the formatter on multi-line blocks), eliminating bracket-counting fatigue:

```lisp
(fn@main build-summary (entry)
  ...
/fn@main)
```

---

## 3. Three Clean Semantic Boundaries

| Boundary | Rule | Why It Matters |
|---|---|---|
| **`:keyword` vs `"string"`** | Strictly distinct (`:draft != "draft"`); `:keyword` is also a 1-arg field accessor | Structural keys/enums never collide with user-facing text |
| **`Module` vs `Map`** | `(import ... as alias)` requires an alias; `alias/fn` is exclusive to modules | Tool namespaces stay completely separate from data Maps, making go-to-def and rename unambiguous |
| **Pure Libraries vs Host Documents** | Libraries only define & `export` pure helpers; host documents carry domain declarations | Reusable logic stays pure and portable while content files stay declarative |

> **Comments**: `;` line comments, `;;` doc comments attached to immediately following top-level items (for hover tooltips), and `#{ ... }` nestable block comments.

---

## 4. Four Host Extension Points

The language core stays minimal—basic values (`Nil`, `Bool`, `Number`, `String`, `Keyword`, `List`, `Map`, `Pair`, `Module`, `Function`) plus essential collection/text/logic primitives—while hosts tailor the dialect through four clean hooks:

1. **Typed Tag Protocol `#scheme:target` (Signature Extension Point)**  
   Uniformly lexed as `#scheme:name` or `#scheme:"quoted target"`, registered by the host in three roles:
   - **Module routes**: e.g. `#core:std`, `#file:"common.lib"`.
   - **Compile-time literals / enums**: e.g. `#status:draft`, `#level:warn`, `#color:39c5bb`—validated at parse time with instant completion.
   - **Entity references**: e.g. `#entity:alpha`, `#group:core`, `#rule:fallback`—paired with allowed declaration kinds to unlock hover, go-to-definition, missing-ref diagnostics, and project-wide safe rename out of the box.
2. **Host Top-Level Declarations `(define-<kind> id ...)` / `(override-<kind> id ...)`**  
   Hosts register domain-specific declaration heads (automatically disallowed inside expressions and pure libraries) and decode config Maps through a shared closed-world `MapReader` (whitelisting allowed `:keyword` fields and treating explicit `=> nil` uniformly as absent unless explicitly inspected).
3. **Domain Builtins & Opaque Host Values**  
   A single-source-of-truth **Catalogue** registers host functions, arity/signature contracts, and summaries—feeding evaluation, static checking, and editor help simultaneously. Complex host objects (handles, query views, graph nodes) pass through as opaque values.
4. **Incremental Tooling Tiers**
   - **Minimal Core**: lexer/parser + lexical scoping + evaluator + memory/disk snapshot loader is enough to run full scripts and configs.
   - **Full Ergonomics**: layer on (a) an **idempotent formatter** (auto-handling multi-line closing tags and comma-free multi-line collections), (b) **zero-eval static analysis** (unresolved refs, arity, unused bindings, and capture-checked safe rename—expanding `{:alias}` into `{:alias => new-name}` so Map keys stay intact), and (c) **cancellable observer/watch debugging**.

---

## 5. Heuristic End-to-End Example

With a host registering `#entity:`, `#group:`, `#status:`, `#tag:` schemes and `define-entity` / `define-bundle` declarations, authoring looks like this:

```lisp
;; common.lib — Pure library module: reusable filtering & formatting helpers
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
;; main.dsl — Host document: declarative entities & composite definitions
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
