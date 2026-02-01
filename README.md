# Icey's AI Skills Collection

A collection of useful AI Skills for Claude, Cursor, Windsurf, and other AI coding assistants.

## 🛡️ skill-reviewer

A security auditing tool for third-party Skills. Detects 16+ dangerous patterns including:

- 🔴 Remote control code (reverse shells)
- 🔴 Privileged YAML configurations (`allowed-tools: Bash`)
- 🟠 Data exfiltration (sending files to external servers)
- 🟠 Sensitive file access (SSH keys, AWS credentials)
- 🟠 File deletion operations
- 🟡 Prompt injection attempts

### Installation

```bash
npx skills add https://github.com/Icey-Lan/icey-skills --skill skill-reviewer
```

### Usage

Simply ask your AI assistant to review a skill:

```
Please review this skill for security:
https://github.com/xxx/skill-name
```

Or paste the SKILL.md content directly:

```
Please review this skill:

---
name: xxx-skill
description: xxx
---

(SKILL.md content here)
```

### Output

The skill generates a visual security report with:

- Color-coded risk rating (🟢🔵🟡🟠🔴)
- Plain-language explanations of each risk
- Specific recommendations
- Worst-case scenario warnings

## License

MIT

## Author

Icey-Lan
