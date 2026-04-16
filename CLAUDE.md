# Nautilus — Claude Code Configuration

## Multi-Agent Workflow

All non-trivial tasks in this repository follow a **four-agent pipeline**. Agents must be invoked in order.

```
thinker → explorer → implementer → reviewer
```

### Agent Order (strict)

| # | Agent | Role | When to skip |
|---|-------|------|--------------|
| 1 | **thinker** | Analyse the task, reason through approaches, produce a step-by-step plan | Never — always run first |
| 2 | **explorer** | Deep-dive the codebase, trace call chains, document context for the implementer | Only for trivial single-line fixes |
| 3 | **implementer** | Make all code changes, following the plan and context report | Never — this is where edits happen |
| 4 | **reviewer** | Verify correctness, security, style, and test coverage before committing | Only if the implementer made zero changes |

### How to trigger the workflow

When given a task, always start with:

```
Agent(subagent_type="thinker", prompt="<task description>")
```

Do not run the explorer, implementer, or reviewer until the thinker has returned its plan.

---

## Project Overview

**NautilusTrader** is a production-grade, high-performance algorithmic trading platform written in Python, Cython, and Rust.

### Architecture

```
NautilusKernel
├── DataEngine        — market data subscriptions and publishing
├── ExecutionEngine   — order lifecycle management
├── RiskEngine        — pre-trade risk checks
├── Portfolio         — account and position tracking
├── Cache             — shared in-process state
├── MessageBus        — event pub/sub backbone
└── Trader
    ├── Strategy[]    — user-defined trading logic
    ├── Actor[]       — general-purpose event handlers
    └── ExecAlgorithm[] — order execution algorithms (TWAP, etc.)
```

### Key Directories

| Path | Contents |
|------|----------|
| `nautilus_trader/` | Main Python package |
| `nautilus_trader/system/` | Kernel, config, builder |
| `nautilus_trader/trading/` | Strategy, Trader, config |
| `nautilus_trader/common/` | Actor, config, base classes |
| `nautilus_trader/execution/` | Execution engine and algorithms |
| `nautilus_trader/examples/` | Example strategies and algorithms |
| `crates/` | Rust backend (25+ crates) |
| `tests/` | Test suite mirroring package structure |
| `examples/` | Runnable backtest and live scripts |

### Development Rules

1. **Backtest/live parity**: Strategy code must behave identically in backtesting and live trading.
2. **Cython discipline**: `.pyx`/`.pxd` changes require a build (`make build` or `poetry run python build.py`). Do not edit these files without noting the build requirement.
3. **Config objects**: Must subclass `NautilusConfig` (a `msgspec.Struct`). Use proper type annotations.
4. **No speculative features**: Implement exactly what was asked. No extra abstractions.
5. **Security**: No hard-coded credentials, no `eval`, no shell injection vectors.

### Running Tests

```bash
# Unit tests (fast)
pytest tests/unit_tests/

# Integration tests
pytest tests/integration_tests/

# Specific module
pytest tests/unit_tests/trading/

# With coverage
pytest --cov=nautilus_trader tests/unit_tests/
```

### Linting

```bash
ruff check nautilus_trader/
mypy nautilus_trader/
```
