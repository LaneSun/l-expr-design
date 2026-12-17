# L-Expr：面向 LLM 的 Lisp 衍生语法

> 本文整理自 [janet-lang/janet#1940](https://github.com/janet-lang/janet/issues/1940) 中 LaneSun 的提案正文与回复（2026 年 11 月）。原 issue 已关闭，该提案未并入 Janet 核心。

## 背景：LLM 与 Lisp 括号

人类写 Lisp 代码时，往往依赖编辑器的高亮来确认括号数量是否正确；但对 LLM 来说，维护 Lisp 括号相当困难，这也是 Lisp 一直难以在 LLM 场景中大规模使用的原因之一。

作者在开发过多个需要支持 LLM 操作的 DSL 项目后，最终采用了一种 Lisp 衍生语法。此前也尝试过 XML、JSON、Lisp 等方案，但各自都有问题。

## 提案：为 Lisp 增加可选的闭合部分

L-expr 在常规 Lisp 列表的尾部增加一个可选的闭合部分：

- 一般用于关闭跨越多行的块；
- 配合缩进，可以清楚表明闭合部分对应的是哪一个起始点；
- 单行表达式仍保留原有的 Lisp 语法。

下面是在 issue 中给出的 Janet 风格示例：

```lisp
(defn sum3
  "Solve the 3SUM problem in O(n^2) time."
  [s]
  (def tab @{})
  (def solutions @{})
  (def len (length s))
  (for k 0 len
    (put tab (s k) k)
  /for)
  (for i 0 len
    (for j 0 len
      (def k (get tab (- 0 (s i) (s j))))
      (when (and k (not= k i) (not= k j) (not= i j))
        (put solutions {i true j true k true} true)
      /when)
    /for)
  /for)
  (map keys (keys solutions)))

(let [arr @[2 4 1 3 8 7 -3 -1 12 -5 -8]]
  (printf "3sum of %j: " arr)
  (printf "%j" (sum3 arr))
/let)
```

> 闭合部分中的 `/` 符号是作者在自己 DSL 中采用的风格，与 Janet 本身无关。

## 对照实验

由于这些经验此前没有做过真正的对照实验，作者花了一些时间补做实验。核心结论如下：

- **常规 Lisp 代码**：标准语法与优化语法几乎没有差别。当嵌套达到 128 层时，优化语法有百分之几的失败率；作者认为这是因为模型没有专门针对该语法做过后训练（使用模型为 DeepSeek V4.1 Flash）。
- **基于 Lisp 的 DSL**（如 PEG 语法组合子）：它们可能落在常规训练数据的分布之外，此时标准语法的表现远差于优化语法，而且标准语法下的思维链明显更长。

作者附上的实验说明图：

![实验说明图：Lisp 标准语法与带闭合标签语法的闭括号准确率、推理开销对比](assets/experiment-explainer.png)

## 思考脉络：为什么是 L-expr

- **早期 LLM 开发阶段**（工具调用尚未普及）：工作需要一个能通过 LLM 动态生成界面的项目。作者测试了许多输出格式，最终选用了 S-expr。当时 JSON 已经得到 LLM 的专门后训练，正确率高于 S-expr，但对结构的理解明显不如 S-expr。
- **随后几年**：又有多次为 LLM 开发 DSL 的机会。在相当长一段时间里，XML 始终是最佳选择，兼顾了准确性与结构理解的清晰度。
- **对 S-expr 的遗憾**：S-expr 确实优雅简洁，写语法解析器也令人愉快，但括号问题一直很烦人。作者经常开发 DSL，代码往往明显偏离 Lisp 家族，只是借用了 S-expr 的形式。
- **L-expr 的提出**：几个月前，作者提出了这种语法改进，并称之为 L-expr。经过数月实践，发现 LLM 处理这种语法相当好，最终认定它是最佳选择：它融合了 XML 与 S-expr，同时规避了两者的缺点。
- **为何转向 Janet 提案**：作者理解 Lisp 社区可能不喜欢这种改动；但考虑到用 Lisp 实现 DSL 非常轻松，不希望 LLM 在较深入的 Lisp 用例中表现脆弱，从而损害各类嵌入式专用 DSL。于是作者转向 Janet（一直将它视为更高级、更合理的 Lua），并在 Janet 上提出了这一语法。

## 相关文档

- [DESIGN.zh.md](DESIGN.zh.md)：通用嵌入式 L-Expr DSL 设计概要（中文）
- [DESIGN.en.md](DESIGN.en.md)：General-Purpose Embedded L-Expr DSL — Heuristic Design Overview（英文）

## 许可

本仓库以 [BSD Zero Clause License (0BSD)](LICENSE) 发布。
