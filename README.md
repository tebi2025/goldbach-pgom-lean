# PGOM Lean 4 形式化项目

PGOM (Parity-Graded Ordered Monoid) Lean 4 形式化，基于 Chen-Qian 恒等式与螺旋矩形 Riemann 和模型。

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
```

### 2. 构建项目
```bash
cd pgom_lean
lake build
```

首次构建会自动下载 Mathlib 依赖（约 2-5 GB），需稳定外网。

### 3. 预期结果
- 9 条定理中 6 条完整证明
- 3 条含 `sorry` 占位（附详细证明策略注释）
- `sorry` 是 Lean 4 的合法占位符，`lake build` 将成功编译，仅输出 warning

### 证明状态
| 定理 | 状态 | 证明方法 |
|------|------|----------|
| k_nonneg | 完整 | sq_nonneg |
| chen_qian_spiral | 完整 | ring + k_nonneg |
| residual_nonneg | 完整 | mul_nonneg 链 |
| dilution_range | 完整 | sq_nonneg + sq_lt_sq + div_lt_one_of_lt |
| m2_spiral | 完整 | rfl |
| parity_independence | 完整 | mul_eq_zero_iff 链 |
| spiral_graded_nonneg | M≥0 部分 sorry | 需 min/max 引理 + linarith |
| riemann_convergence | sorry | 需 squeeze theorem + floor 引理 |
| residual_vanishes | sorry | 需 squeeze theorem |
EOF