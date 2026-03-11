---
name: chrome-agent
description: "Direct Chrome browser control via CDP. Use when user says: chrome, browser, tab, screenshot, navigate, open tab, close tab, page snapshot, eval js, click element, fill form, chrome-agent. Use for any browser automation task — claiming on Polymarket, reading web pages, clicking buttons."
allowed-tools: Bash(~/.claude/skills/chrome-agent/scripts/chrome *), Read
---

# Chrome Agent Skill

Direct Chrome DevTools Protocol (CDP) CLI — no MCP middleware.

## Trigger Words
Use when user says: "chrome", "browser", "tab", "screenshot", "navigate", "open tab", "close tab", "page snapshot", "eval js", "click element", "fill form", "chrome-agent"

## Prerequisites
- Chrome running with `--remote-debugging-port=9222`
- Python 3 + `websockets` package

## CLI Tool
`~/.claude/skills/chrome-agent/scripts/chrome`

## Commands

```bash
# List tabs
chrome tabs

# Evaluate JavaScript (tab by index or name match)
chrome eval <tab> '<js>'
chrome eval whatsapp 'document.title'
chrome eval 0 '1+1'

# Navigate
chrome navigate <tab> <url>

# Screenshot (save to file or output base64)
chrome screenshot <tab> [path]
chrome screenshot whatsapp /tmp/wa.png

# Page structure (simplified a11y tree)
chrome snapshot <tab>

# Click element by CSS selector
chrome click <tab> <selector>
chrome click google 'button[name=btnK]'

# Fill input by CSS selector
chrome fill <tab> <selector> <value>
chrome fill google 'input[name=q]' 'hello world'

# Open new tab
chrome new <url>

# Close tab
chrome close <tab>
```

## Tab Selection
- **By index:** `chrome eval 0 '...'` (use `chrome tabs` to see indices)
- **By name/URL match:** `chrome eval whatsapp '...'` (case-insensitive partial match)
- If multiple tabs match, shows disambiguation list

## Usage from Claude Code
Always use via Bash tool:
```bash
~/.claude/skills/chrome-agent/scripts/chrome tabs
~/.claude/skills/chrome-agent/scripts/chrome eval whatsapp 'document.title'
```

## Config
`~/.claude/skills/chrome-agent/chrome-config.json`:
```json
{
  "port": 9222,
  "host": "localhost",
  "timeout": 10
}
```

## Advantages over Chrome DevTools MCP
- No middleware layer — direct WebSocket to Chrome
- Faster (no MCP overhead)
- Works in sub-agents via Bash (MCP tools not available in sub-agents)
- Simple CLI — easy to compose with other tools
- No snapshot size limits blowing up context (snapshot is JS-based, capped at 500 elements)
