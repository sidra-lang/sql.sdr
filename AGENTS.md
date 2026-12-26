# AGENTS.md — Maintenance & PR Rules (`sql.sdr`)

Pure-Sidra, zero-dependency database protocol & typed SQL layer (`SqlVal`, `RowDecoder`, `ToRow`, `SqlConn`, `sql.dsl`, `sql.migrate`).

## Invariants

- **Zero C/FFI dependencies**: Keep `sidra.toml` free of `[deps]` and `[target.native]` so `sql` builds cleanly across `native`, `wasm32`, `wasm-gc`, `js`, and `ios`.
- **Single-parameter `SqlConn`**: Keep `concept SqlConn c` single-parameter so static monomorphization resolves cleanly across all drivers.
- **100% Parameterized DSL**: `sql.dsl` must always emit `?`/`$N` placeholders + `List SqlVal` rather than interpolating string literals.
- **Verification**:
  ```sh
  MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
  MACOSX_DEPLOYMENT_TARGET=14.0 sidra doc sql >/dev/null
  MACOSX_DEPLOYMENT_TARGET=14.0 sidra test
  ```

## 纯 Sidra 工程铁律

- **纯 Sidra 铁律**：本仓库业务逻辑一律用纯 Sidra（`.sdr`）编写，只允许最小平台宿主胶水（如系统/Web/Metal/Audio API 桥接）；严禁绕道用 TS/JS/Swift/Python 等写业务逻辑。若 Sidra 语言或标准库对目标平台支持不足，优先补齐 Sidra 自身能力而非在下游绕道。
- **Verify 规范**：可判定不变量优先用 `sidra verify`（`verified def`）覆盖并接入热路径单一事实来源；严禁手写脱离生产迁移函数的独立纸面 `*_protocol.sdr` 模型。
