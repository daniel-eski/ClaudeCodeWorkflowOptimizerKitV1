---
name: workflow-reflection
description: Analyzes completed work to suggest Claude Code workflow optimizations. Use when reflecting on what we did, improving workflows, optimizing for next time, or when asked how to make similar tasks faster or better.
---

# Workflow Reflection & Optimization

When invoked, analyze the current session's work to identify optimization opportunities.

## Analysis Framework

### 1. Session Retrospective
Review what was accomplished:
- What was the main task or goal?
- What files were read, modified, or created?
- What tools and approaches were used?
- How many iterations or corrections were needed?

### 2. Efficiency Analysis
Identify friction points:
- What information did I lack that slowed progress?
- What was repetitive or could be automated?
- Where did I make assumptions that had to be corrected?
- What patterns emerged that could be codified?

### 3. Context Gaps
What would have helped:
- Missing documentation or conventions?
- Patterns that weren't discoverable from the codebase?
- External knowledge that had to be searched for?
- Project-specific rules or preferences?

### 4. Optimization Recommendations

For each recommendation, provide:
- **What**: Specific optimization
- **Why**: How it addresses identified friction
- **Implementation**: Exact file content to create/modify

#### Recommendation Categories

**CLAUDE.md Additions** - For persistent project/user instructions:
```markdown
# Example addition to CLAUDE.md
## [Section Name]
[Specific instructions discovered from this session]
```

**Custom Slash Commands** - For repeated prompt patterns:
```markdown
# ~/.claude/commands/[name].md or .claude/commands/[name].md
---
description: [What this command does]
---
[Prompt content with $ARGUMENTS placeholder if needed]
```

**Custom Skills** - For domain knowledge that should auto-invoke:
```markdown
# ~/.claude/skills/[name]/SKILL.md or .claude/skills/[name]/SKILL.md
---
name: [skill-name]
description: [When Claude should use this - include trigger phrases]
---
[Instructions and knowledge]
```

**Hooks** - For automated checks or transformations:
```json
// Add to .claude/settings.json
{
  "hooks": {
    "[EventName]": [{
      "matcher": "[pattern]",
      "hooks": [{"type": "command", "command": "[script]"}]
    }]
  }
}
```

## Output Format

Structure your reflection as:

### Session Summary
[Brief description of what was accomplished]

### What Worked Well
- [Effective approaches worth preserving]

### Friction Points Identified
- [Specific inefficiencies or blockers]

### Recommended Optimizations

#### 1. [Optimization Name]
- **Type**: [CLAUDE.md | Command | Skill | Hook]
- **Scope**: [User-level | Project-level]
- **Rationale**: [Why this helps]
- **Implementation**:
```
[Exact file content to create]
```

#### 2. [Next optimization...]

### Implementation Priority
[Order recommendations by impact/effort ratio]

## Important Notes

- Focus on optimizations with clear, repeatable value
- Prefer simple solutions over elaborate configurations
- Consider whether optimizations should be user-level (personal) or project-level (team-shared)
- Only suggest hooks for genuinely automatable checks, not general guidance
