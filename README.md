# Report Annotator

A standalone HTML report annotation tool. Open `annotator.html` in any browser, drop in any HTML report, and add structured feedback with types, priorities, and Claude Code integration.

## Usage

1. Open `annotator.html` in any browser (works offline via `file://`)
2. Drag & drop an HTML report or click "Choose File"
3. Click any element to annotate — select type, priority, add comment
4. Export as JSON, Markdown, or copy a Claude Code prompt

## Features

- **Iframe isolation** — report CSS/JS can't break the annotator
- **Annotation types** — Question, Data Issue, Change Request, Approval, Highlight
- **Priority levels** — Low, Medium, High (color-coded)
- **Hover-to-highlight** — annotations highlight in report only when hovering the sidebar card
- **Auto-save** — annotations persist in localStorage (restored on reload)
- **Reviewer name** — remembered across sessions, included in exports
- **Export formats** — JSON, Markdown table, Claude Code prompt
- **Claude Code integration** — generates a structured prompt to paste directly into Claude Code
- **Collapsible sidebar** — toggle button on right edge
- **HTML editor** — edit report source and preview changes
- **Keyboard shortcuts** — `Cmd/Ctrl+Enter` save, `Escape` cancel

## Claude Code Integration

Click **"Claude Code"** in the toolbar to copy a structured prompt. Paste it into Claude Code and it will know exactly which elements to fix, grouped by type and sorted by priority.

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Cmd/Ctrl + Enter` | Save annotation |
| `Escape` | Cancel annotation |

## No Dependencies

Single HTML file. No server, no CDN, no build step. Works on any machine.
