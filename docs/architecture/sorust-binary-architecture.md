# wellmanifest/sorust Architecture in `cotutorial`

`cotutorial` follows `wellmanifest/sorust` (`[build-system] build-backend = "sorust.backend"`):

1. **Cython-compiled Python module** (`src/cotutorial/_compiled.py` -> `_compiled.cpython-313-x86_64-linux-gnu.so`): normalized transcript processing & local DAG helpers compiled to native `.so`, with pure `.py` stripped from the wheel.
2. **Pure-Rust `cdylib` Kernel** (`crates/cotutorial-kernel/`, `include/cotutorial_kernel.h` -> `cotutorial/_native/libcotutorial_kernel.so`) exporting panic-safe C ABI v1:
   - `cotutorial_kernel_abi_version()` -> `1`
   - `cotutorial_hash_canonical_v1()` -> pure-Rust SHA-256 canonical hashing
   - `cotutorial_redact_secrets_v1()` -> strips PEM blocks, `oqllm_live_`, `pa_at_`, `pa_hf_`, `lk_exec_`, `tmrcpt1.`, `github_pat_`, `ghp_`, `gho_`, `glpat-`, `sk-`, `Bearer `
   - `cotutorial_validate_dag_v1()` -> Kahn topological wave planner with cycle rejection
   - `cotutorial_match_intent_v1()` -> PL/EN ASCII-folded stem matcher
3. **Packaged Manifest** (`cotutorial/sorust-artifacts.json`, schema `sorust.artifacts/v2`): verified at import/startup via SHA-256 before executing native kernels.
4. **Wellman Manifest Router**: `wellman adopt auto` / `wellman check` automatically detects `[tool.sorust]`, `uriprocess.json`, `contracts/*scope*.json`, `dockuri.json`, `goal.yaml`, `openapi/`, `webpage.yaml`, and `deployment.json`.
