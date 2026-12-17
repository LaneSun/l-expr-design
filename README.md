# L-Expr: An LLM-Friendly Lisp-Derived Syntax

**English** | [中文](README.zh.md)

> Compiled from LaneSun's proposal and replies in [janet-lang/janet#1940](https://github.com/janet-lang/janet/issues/1940) (November 2026). The issue is closed and the proposal was not merged into Janet core.

## Background: LLMs and Lisp Parentheses

When humans write Lisp code, they often rely on editor highlighting to ensure the number of parentheses is correct. For LLMs, however, maintaining Lisp parentheses is quite difficult, and this has consistently been one of the factors preventing Lisp from being used at scale with LLMs.

After developing several projects involving DSLs that needed to support LLM operations, the author eventually adopted a Lisp-derived syntax with the adjustments described below. Previously, XML, JSON, Lisp, and other approaches had been used, but all of them had some kind of problem.

## Proposal: Add an Optional Closing Part to Lisp Lists

L-expr adds an optional closing part to the tail of a list in regular Lisp syntax:

- It is generally used to close blocks that span more than one line;
- Together with indentation, it clearly indicates which starting point the end corresponds to;
- Single-line expressions retain the original Lisp syntax.

Below is the Janet-style example from the issue:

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

> The `/` symbol used in the closing part is the style the author uses in his own DSL and is unrelated to Janet.

## Controlled Experiment

These were experiences accumulated during regular development, and there had been no real comparative experiment. To address that, the author spent some time constructing one. The key conclusions were:

- **Regular Lisp code**: There is almost no difference between standard syntax and the optimized syntax. At a nesting depth of 128 levels, the optimized syntax had a failure rate of a few percentage points; the author attributes this to the model not being specifically post-trained on it (model: DeepSeek V4.1 Flash).
- **Lisp-based DSLs** (such as PEG grammar combinators): These may fall outside the distribution of regular training data. In that setting, the model performs far worse with standard syntax than with the optimized syntax, and the chain of thought under standard syntax is much longer.

Experiment explainer image attached by the author:

![Experiment explainer: closing-parentheses accuracy and reasoning overhead comparing standard Lisp syntax with labeled-closer syntax](assets/experiment-explainer.png)

## Related Documents

- [DESIGN.en.md](DESIGN.en.md): General-Purpose Embedded L-Expr DSL — Heuristic Design Overview (English)
- [DESIGN.zh.md](DESIGN.zh.md): 通用嵌入式 L-Expr DSL 设计概要（中文）

## License

This repository is released under the [BSD Zero Clause License (0BSD)](LICENSE).
