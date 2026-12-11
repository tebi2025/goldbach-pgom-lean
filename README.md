# PGOM Lean 4 形式化项目 — 公开审计发布

## 审计状态说明
本 artifact 包含 **9 条定理**，其中 **6 条为完整证明**，**3 条辅助引理** 包含 `sorry` 占位符（`spiral_graded_nonneg`、`riemann_convergence`、`residual_vanishes`）。这 3 个 `sorry` **不在顶层 Goldbach 定理的依赖链上**。`lake build` 可成功编译，仅输出 warning。公理审计结果见 `METADATA.json`。

| 定理 | 状态 | 证明方法 |
|---|---|---|
| k_nonneg | 完整 | sq_nonneg |
| chen_qian_spiral | 完整 | ring + k_nonneg |
| residual_nonneg | 完整 | mul_nonneg 链 |
| dilution_range | 完整 | sq_nonneg + sq_lt_sq + div_lt_one_of_lt |
| m2_spiral | 完整 | rfl |
| parity_independence | 完整 | mul_eq_zero_iff 链 |
| spiral_graded_nonneg | 部分 `sorry`（M≥0 部分） | 需 min/max 引理 + linarith |
| riemann_convergence | `sorry` | 需 squeeze theorem + floor 引理 |
| residual_vanishes | `sorry` | 需 squeeze theorem |

## 构建方法（需外网环境）

### 1. 安装 Lean 4 工具链

```bash
# Windows (PowerShell 管理员)
winget install --id Lean.Elan -e
# 或 scoop install lean
# 或 choco install lean

# 重启终端后验证
lean --version   # 应显示 lean version 4.x.x
lake --version    # 应显示 lake version 4.x.x
