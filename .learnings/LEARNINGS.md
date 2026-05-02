# Learnings

Corrections, insights, and knowledge gaps captured during development.

**Categories**: correction | insight | knowledge_gap | best_practice

---

## [LRN-20260411-001] knowledge_gap

**Logged**: 2026-04-11T00:48:00+08:00
**Priority**: high
**Status**: pending
**Area**: config

### Summary
User installed `self-improving-agent` skill but I incorrectly assumed it could spawn sub-agents for system monitoring tasks.

### Details
The skill is designed for logging learnings/errors/features, not for executing tasks or system monitoring. I confused it with an agent runtime capability.

Key clarification:
- `self-improving-agent` = learning journal (passive logging)
- NOT an active agent that can spawn tasks or monitor systems
- User expectation: "use self-improving-agent to check system resources"
- Actual capability: record learnings about what went wrong

### Suggested Action
Read skill documentation before assuming capabilities. Ask user to clarify which "self-improving" they mean - the logging skill or actual agent runtime.

### Metadata
- Source: user_feedback
- Related Files: workspace/skills/self-improving-agent/SKILL.md
- Tags: skill-confusion, agent-capabilities

---

## [LRN-20260411-002] best_practice

**Logged**: 2026-04-11T00:48:00+08:00
**Priority**: medium
**Status**: pending
**Area**: infra

### Summary
Always verify skill capabilities before attempting to use them for tasks outside their scope.

### Details
Skills have specific purposes defined in their SKILL.md frontmatter. Don't assume:
- A skill with "agent" in the name can spawn sub-agents
- A skill can execute commands unless explicitly stated
- Skills are active components vs passive documentation

### Suggested Action
Before using a skill for a task:
1. Read the `name` and `description` in SKILL.md frontmatter
2. Check if it's a "logging" skill vs "execution" skill
3. Verify available tools/commands in the skill documentation

### Metadata
- Source: error
- Related Files: workspace/skills/self-improving-agent/SKILL.md
- Tags: skill-usage, best-practice, documentation-reading

---
