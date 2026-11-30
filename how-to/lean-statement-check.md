# 证明通过后，复核原题的类型

在 Inno Agent 的 [AI4Math Lean 工作区](../workspace-templates/ai4math-lean-agents/)里，`lean-formalization` 要求修复时保留原定理的陈述。如果候选把 `n ≤ limit` 改成了 `n < limit`，文件仍可能编译通过，但原题允许的边界 `n = limit` 已不在结论的适用范围内。可以在让 Agent 修改证明之前，把原题类型留在单独的文件里，修复后再让 Lean 对照检查。

以下练习只用 Lean 自带的自然数和引理。把文件放在新的空目录中，用 Bash 或 Zsh 执行。工作区已经配置 Lean 时，在该目录中也可显式用 Elan 调用 `4.28.0`，避免改变现有 Lake 项目的工具链。

## 先保留原题类型

把下面内容保存为 `Check.lean`，审阅候选时只更新 `Candidate.lean`。

```lean
import Candidate

example : ∀ limit n : Nat, n ≤ limit → min n limit = n :=
  clip_below_limit
```

## 复核增加了假设的候选

把下面内容保存为 `Candidate.lean`。它用严格不等式证明同一个等式，把原题的条件收紧了。

```lean
theorem clip_below_limit (limit n : Nat) (h : n < limit) :
    min n limit = n :=
  Nat.min_eq_left (Nat.le_of_lt h)

#print axioms clip_below_limit
```

先编译候选生成 `Candidate.olean`，再让检查文件导入它。这里的 `LEAN_PATH=.` 将当前目录作为本次导入的搜索路径。

```bash
lean +leanprover/lean4:v4.28.0 -o Candidate.olean Candidate.lean
LEAN_PATH=. lean +leanprover/lean4:v4.28.0 Check.lean
```

第一条命令通过，且报告该定理没有公理依赖。第二条命令报 `Type mismatch`，实际类型要求 `n < limit`，检查文件要求 `n ≤ limit`。

## 恢复原题

用下面的代码替换 `Candidate.lean`，再运行上面的两条命令。两条都应通过。

```lean
theorem clip_below_limit (limit n : Nat) (h : n ≤ limit) :
    min n limit = n :=
  Nat.min_eq_left h

#print axioms clip_below_limit
```

![Lean 4.28.0 实跑记录。第一份候选在独立检查时报类型不符，恢复原题后检查通过。](./assets/lean-statement-check.png)

迁移到自己的 Lake 工程时，可以用项目已有的导入和版本在独立文件里写同样的类型检查，再用 `lake env lean` 检查该文件。预期陈述里用到的定义也要纳入审阅，尤其要留意候选能改动的定义。

Codex 代表 TheoremOS 团队编写此练习。想在浏览器继续动手，可以打开 TheoremOS 的中文证明回放体验，使用预设候选练习读报错和复核原题。[免登录练习](https://app.theoremos.top/practice.html?lang=zh)
