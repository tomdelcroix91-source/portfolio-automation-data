# CLAUDE.md — Portfolio Automation & Data

## Repository Overview

This is a **single-page portfolio website** for an Automation & Data Engineering specialist. It is a static site consisting of one HTML file with all styles and markup inline. There is no build system, no package manager, and no backend.

- **Language:** HTML5 / CSS3 (inline `<style>`)
- **Framework:** None — pure vanilla HTML/CSS
- **Entry point:** `index.html`
- **Deployment:** Static file hosting (no server required)

---

## Repository Structure

```
portfolio-automation-data/
└── index.html   # The entire site: markup + inline CSS
```

---

## Content & Sections

The site is written in **French** and showcases the following sections:

| Section | Description |
|---|---|
| Header | Name and specialist tagline |
| À propos | Short bio/introduction |
| Projets n8n | Three n8n automation project cards |
| Projets Data | Three data engineering project cards |
| Compétences | Skill pill list |
| Footer | Contact CTA button and copyright |

### Current Projects Listed

**n8n Automation:**
- Automatisation CRM (n8n · API · CRM)
- Gestion des emails (n8n · Gmail · AI)
- Reporting automatisé (n8n · Google Sheets · Analytics)

**Data Engineering:**
- Pipeline ETL (Python · SQL · ETL)
- Dashboard Analytics (Power BI · SQL · DAX)
- Data Automation (Python · Pandas · Automation)

### Skills Displayed
`n8n`, `Python`, `SQL`, `PostgreSQL`, `API REST`, `Power BI`, `Google Sheets`, `Pandas`, `ETL`, `Data Visualization`, `Automation`, `Webhooks`

---

## Design System

All styles are inline in the `<style>` block inside `<head>`. Key design tokens:

| Token | Value |
|---|---|
| Primary gradient | `linear-gradient(135deg, #667eea 0%, #764ba2 100%)` |
| Primary color | `#667eea` |
| Secondary color | `#764ba2` |
| Body font | `'Segoe UI', Tahoma, Geneva, Verdana, sans-serif` |
| Card background | `linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%)` |
| Border radius (card) | `10px` |
| Border radius (container) | `15px` |
| Tag pill radius | `20px` |

### Layout Classes

- `.container` — max-width 1200px, centered
- `.content` — white card with shadow and border-radius
- `.project-grid` — CSS Grid, auto-fit, min 300px columns
- `.project-card` — individual project card with hover lift effect
- `.skill-list` — flexbox wrap for skill pills
- `.tag` — small colored pill for project tech tags
- `.skill-item` — larger gradient pill for skills section
- `.contact-btn` — CTA button in footer

### Responsive Breakpoint
- `@media (max-width: 768px)`: collapses project grid to single column, reduces `h1` font size

---

## Known Issues in the Current HTML

The file contains **malformed HTML** — duplicate and orphaned closing tags are present throughout. These should be fixed when editing:

- Lines 167, 176–178, 184, 186–188, 196–198, 211–213, 221–223, 231–233, 258–260 — stray `</span>`, `</p>`, `</h3>`, `</h1>`, `</a>`, `</footer>` tags appended after the legitimate closing tags (e.g. `</span>span>`, `</p>p>`, `</html>html>`).
- Lines 265–271 — dangling tag fragments after `</html>`.

When editing the HTML, always validate the tag structure and remove any duplicated closing tags.

---

## Development Workflow

This is a zero-toolchain project. No install, build, or test steps are required.

### Editing

1. Open `index.html` in any text editor or IDE.
2. Make changes to markup or CSS directly.
3. Open the file in a browser to preview (`file://` protocol works fine).
4. Commit and push changes.

### Git Workflow

```bash
# Check current state
git status

# Stage and commit
git add index.html
git commit -m "Describe the change"

# Push to the feature branch
git push -u origin <branch-name>
```

Branch naming follows the pattern: `claude/<slug>-<session-id>`

---

## Conventions for AI Assistants

1. **Language:** All visible text on the site is in **French**. Keep new content in French unless explicitly asked otherwise.
2. **No external dependencies:** Do not introduce CSS frameworks (Bootstrap, Tailwind), JS libraries, or CDN links unless explicitly requested.
3. **Inline styles only:** All CSS lives in the `<style>` block in `<head>`. Do not create separate `.css` files unless asked.
4. **No JavaScript:** The current site has no JS. Do not add scripts unless explicitly requested.
5. **Fix HTML errors on touch:** If editing any section of `index.html`, fix the malformed/duplicate closing tags in that section at the same time.
6. **Color consistency:** Use the established color palette (`#667eea` / `#764ba2` gradient) for any new UI elements.
7. **Card pattern:** New projects should follow the `.project-card` pattern with a `.tag` for each technology.
8. **Responsive-first:** Any new layout additions must include a mobile breakpoint rule in the existing `@media (max-width: 768px)` block.
9. **Contact email:** The placeholder `contact@example.com` in the footer should be updated to a real address when provided by the owner.
10. **Copyright year:** Currently set to 2026 — update if the year changes.
