# jixiq design notes

These design notes explain why jixiq keeps its cadence trace report sorted, small and free of runtime dependencies.

Scope: cadence trace for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- @reboot and other macros are not portable across schedulers, so the parser treats that case explicitly.
