# Agora Mores — Project Instructions

## What This Is
A Node.js/Express website that renders an Obsidian markdown vault (`content/`) as a public website. The website and the Obsidian app share the same visual theme.

## Key Files
| File | Purpose |
|---|---|
| `main.js` | Express server — `renderHtmlPage()` builds all HTML |
| `public/style.css` | Website stylesheet |
| `content/` | Obsidian vault (markdown notes, assets, `.obsidian/` config) |
| `content/.obsidian/themes/july/theme.css` | Active Obsidian theme |
| `content/.obsidian/appearance.json` | Confirms active theme (`"cssTheme": "july"`) |

## Active Theme: "july" (Tokyo Terminal)
Both the website and Obsidian use the same palette. The theme name is **"july"** — do not rename it.

### Palette Tokens
| Token | Value | Role |
|---|---|---|
| `--tt-bg` / `--july-bg` | `#060507` | Background |
| `--tt-bg-alt` / `--july-bg-alt` | `#2a2436` | Surface, cards |
| `--tt-cyan` / `--july-cyan` | `#34e2e2` | Body text, borders |
| `--tt-yellow` / `--july-yellow` | `#FFE61C` | H1, brand |
| `--tt-orange` / `--july-orange` | `#fe8019` | H2 |
| `--tt-chartreuse` / `--july-chartreuse` | `#7fff00` | H3, bold |
| `--tt-green` / `--july-green` | `#A3FF8C` | Tags, blockquote |
| `--tt-purple` / `--july-purple` | `#8b5cf6` | Accents |
| `--tt-blue` / `--july-blue` | `#3465a4` | Links |
| `--tt-teal` / `--july-teal` | `#116d61` | Dim borders, scrollbar |
| `--tt-gray` / `--july-gray` | `#999998` | Muted text |
| `--tt-pink` / `--july-pink` | `#F1ADFF` | Code tags |
| `--tt-gold` / `--july-gold` | `#E3E9AE` | Highlights |
| `--tt-red` / `--july-red` | `#fc5698` | Errors |

Website uses `--tt-*` prefix; Obsidian theme uses `--july-*` prefix. Same values.

## Always-On Design Elements
These must never be removed:
- **Cursive brand + H1** — `"Segoe Script", "Lucida Handwriting", "Brush Script MT", cursive` with yellow glow
- **Time bar** — live clock in header, monospace, teal border, uppercase
- **Breadcrumb nav** — inside header, monospace, teal border, `>` separators, sessionStorage-based history
- **Scanline CRT overlay** — `body::before` subtle scan lines
- **Animated neon header strip** — `header::before` rainbow gradient animation
- **Custom scrollbars** — teal → cyan hover → purple active

## Fonts
- **Mono**: JetBrains Mono stack — code, time-bar, breadcrumbs, footer, eyebrow
- **Sans**: Avenir / Avenir Next — body text
- **Cursive**: Segoe Script stack — brand, H1 only

## Theme Sync Rule
**website ↔ Obsidian are a shared source of truth.** Any visual change must be applied to both `public/style.css` and `content/.obsidian/themes/july/theme.css`.

## Routing
- `/` → index page with hero + folder sections
- `/:slug` → single markdown note rendered as HTML
- `/sitemap` → full content tree
- Static files: `/assets/*` → `public/`, `/content/*` → `content/`

## Custom Agents
- Source all workspace custom agents from `.github/agents/*.agent.md`.
- Prefer the matching `.github/agents` agent for agent-specific work before using a generic built-in subagent.

## Git Workflow
The repo uses **worktrees** for Copilot sessions. Main branch is at `/Users/tom/Documents/GitHub/agoraMores`. VS Code's workspace always points to the main repo — commit all changes there.

## agCom Markdown Deletion Safety (Hard Rule)
- Never delete markdown files under `agCom/` (`agCom/**/*.md`) because they appear useless, obsolete, duplicate, or low value.
- Deleting any `agCom/**/*.md` requires live in-chat user permission with **double confirmation** (two separate explicit user approvals).
- This requirement cannot be bypassed by autopilot mode, implied approval, or approval-bypass execution contexts.

## Repeated / Rephrased User Requests
- If the user repeats or rephrases a request, treat it as a high-priority correction that the previous change did not fully satisfy.
- Resolve the root cause and apply the fix across all relevant files/selectors/components in scope.
- Do not require repeated user restatement for the same issue; carry the corrected requirement forward for the rest of the task.

## "Looks the Same" / "Didn't Change" Signals
- Treat statements like "looks the same", "still the same", "not anymore", "didn't change", or equivalent as confirmation that the prior implementation failed in practice.
- Reinvestigate active behavior and root cause instead of repeating the same patch.
- Verify and fix all relevant surfaces in scope (selectors, mirrored files, and runtime/cache paths where applicable) before concluding.
