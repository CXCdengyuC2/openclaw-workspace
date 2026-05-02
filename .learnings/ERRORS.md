# Errors

Command failures and integration errors.

---

## [ERR-20260411-001] sessions_spawn

**Logged**: 2026-04-11T00:48:00+08:00
**Priority**: high
**Status**: resolved
**Area**: infra

### Summary
Attempted to spawn sub-agent using `self-improving-agent` skill for system resource monitoring, but skill does not support runtime agent spawning.

### Error
```
Error: streamTo is only supported for runtime=acp; got runtime=subagent
Error: mode="session" requires thread=true so the subagent can stay bound to a thread.
Error: thread=true is unavailable because no channel plugin registered subagent_spawning hooks.
```

### Context
- Attempted to use `sessions_spawn` with skill `self-improving-agent`
- Expected behavior: spawn intelligent agent to analyze system resources
- Actual behavior: multiple configuration errors indicating skill doesn't support this use case

### Resolution
**Resolved**: 2026-04-11T00:48:00+08:00
**Notes**: Realized `self-improving-agent` is a logging/documentation skill, not an agent runtime. User wanted either:
1. Direct system commands (tasklist, Get-Process)
2. Or `healthcheck` skill for system monitoring

### Metadata
- Reproducible: no (misunderstanding, not technical error)
- Related Files: workspace/skills/self-improving-agent/SKILL.md
- See Also: LRN-20260411-001

---
