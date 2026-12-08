# 黎曼猜想 / GRH 人类可读中文证明纲要

> 把 Lean 4 形式化仓库 [leanprover-community/riemann-hypothesis](https://github.com/leanprover-community/riemann-hypothesis) 中约 7.6 万行证明，重述成不用 Lean 就能读懂的中文数学陈述。

## 这是什么

上游仓库证明了：若 L 函数在 Re s > 1/2 上非零（对所有 Dirichlet 特征），则黎曼猜想成立的中线形式也成立；主定理 `New.grh` 就是 GRH 的右半平面形式。本项目用双 Agent 流水线（直译官 → 数学家编辑）把 14 个证明块译成中文，每一处数学断言都注明 Lean 源码出处，并用脚本逐条回查。

- **上游**：`riemann-hypothesis` main @ `c0238967`，工具链 `leanprover/lean4:v4.37.0-rc1`，证明者 Levent Alpöge（with Claude）
- **规模**：14 块 / 401 条源码引用 / 0 条核查失败
- **纯度分级**：8 度（保留较多脚手架）、9 度（默认）、99 度（几乎只剩主命题）

## 文件

| 文件 | 说明 |
|---|---|
| `riemann-hypothesis-zh.md` | 论文版纯 Markdown，脚注引用（GitHub 上自动渲染成脚注） |
| `riemann-hypothesis-zh.docx` | 论文版 Word，学术版式（标题/摘要/目录/章编号/脚注） |

## 怎么读

1. 先看**导言**：主定理 `New.grh` 及四个等价说法的关系。
2. 再按章走：每一章对应一个证明块，开头有「本块干什么」，块内每个声明给出【陈述】【作用】【依据】【证明思路】。
3. **黑盒清单**是诚实标注：哪些结论在本块内没有展开（来自块外或已被折叠）。黑盒比例决定纯度上限，不藏。

## 记法约定

不用 LaTeX，全部是可读记法，方便直接进 Word 和聊天窗口：

- `s.re` = Re s，`ζ(s)`、`χ.LFunction s` = L(s, χ)
- `s.re = 1/2` 就是「位于临界线上」
- `Rᵧ(x)` 表示素数定理余项 `primeRemainder`
- `ℂ(s)` / `ℤ` / `ℕ` 等保持 Unicode 数学符号

## 源码引用怎么对应

正文里每个 `[路径.lean:行号]` 都指向上游仓库 `src/src/` 下的真实声明，例如：

| 引用 | 含义 |
|---|---|
| `New/Reduction/OneSidedBound.lean:230-262` | 主定理 `grh` |
| `Statements.lean` | 四个待证命题 `RiemannZetaZerosOnLine` 等 |
| `Main.lean` | 5 条对外定理 |

在 MD 版里它们被转成脚注（`[^n]`），文末有对照表；在 DOCX 版里是页脚脚注。

## 边界（重要）

- 这是**重述**，不是重新证明。凡是本块内无法展开的结论，都记在黑盒清单里，不臆造。
- 中文陈述忠实于 Lean 源码的**字面断言**，包括假设条件；它不替代形式化证明本身。
- 若与上游仓库冲突，以上游为准。

## 许可

上游仓库为 Apache-2.0；本重述沿用同一许可。
