# Project Pulse Dashboard — Implementation Plan

## Summary
Build Project Pulse, a small static dashboard in `app/` that shows Mona's team projects as polished cards. Each card shows name, owner, status, recentActivity, priority and an optional summary. It runs from the VS Code launch configuration **Run Project Pulse Dashboard**, which serves `app/` with `python3 -m http.server 5500` and opens `index.html`.
Source of requirements: `.github/project-pulse-brief.md`, `.github/steps/3-step.md`, `.github/agents/*.agent.md`.

## File assignments (ownership)
| File | Owner | Notes |
|---|---|---|
| `app/styles.css` | **Designer** | All visual styling. Coder must not edit it. |
| `app/index.html` | **Coder** | Markup plus an inline `<script>` that loads the data and builds the cards. Uses the class names from the contract below. |
| `app/project-data.json` | **Coder** | Sample data that follows the schema below. |
| `.vscode/launch.json` | **Coder** | Strict JSON, no comments. |
| `docs/project-pulse-plan.md` | Planner | This file. |

Don't add any other files (no separate `app.js`). Keep the script inline in `app/index.html`.

## Shared contract (fixed up front so work can run in parallel)
**Data schema (`app/project-data.json`):**
```json
{ "projects": [ { "name": "", "owner": "", "status": "", "recentActivity": "", "priority": "", "summary": "" } ] }
```
- The top-level key must be `projects`. Required fields: `name`, `owner`, `status`, `recentActivity`, `priority`. `summary` is optional.
- `status` must be one of: `On Track`, `At Risk`, `Blocked`, `Completed`.
- `priority` must be one of: `High`, `Medium`, `Low`.
- Include 4–6 projects that together use every status and every priority value.

**CSS class names (Designer styles them; Coder emits them):**
- `.dashboard` is the main wrapper. `.dashboard-header` holds the `<h1>Project Pulse</h1>` and a short subtitle.
- `.project-grid` holds the cards (`<ul>`/`<section>`). Each card is `<article class="project-card">`.
- Inside a card: `.project-name` (h2), `.project-owner`, `.project-summary`, `.project-activity`, `.project-meta`.
- `.status-badge` plus a modifier: `status--on-track | status--at-risk | status--blocked | status--completed`.
- `.priority-badge` plus a modifier: `priority--high | priority--medium | priority--low`.
- `.state-message` shows loading, error and empty states (`.state-message--error` for errors).
- To build a modifier, lowercase the value and replace spaces with `-` (e.g. "At Risk" becomes `status--at-risk`).

**Launch settings:** name `Run Project Pulse Dashboard`, `type: "node-terminal"`, `request: "launch"`, `command: "python3 -m http.server 5500"`, `cwd: "${workspaceFolder}/app"`, `serverReadyAction`: `{ "action": "openExternally", "pattern": "Serving HTTP on .* port ([0-9]+)", "uriFormat": "http://localhost:%s/index.html" }`.

## Designer responsibilities (`app/styles.css` only)
- Build a polished dashboard frontend, not a bare page: a header, a responsive card grid (CSS grid with `auto-fill`/`minmax`, one column on mobile) and readable spacing.
- `.project-card` gets `border-radius`, `box-shadow`, padding and a clear hierarchy (name, then badges, then summary and activity).
- Status and priority badges must be readable as text, not just by color, with at least 4.5:1 contrast (WCAG AA).
- Add visible `:focus-visible` styles. Respect `prefers-reduced-motion` for any hover effects.
- Style `.state-message` for the loading, error and empty states.
- Report back: design decisions, tradeoffs and suggested checks.

## Coder responsibilities
- `app/project-data.json`: valid JSON that follows the schema.
- `app/index.html`:
  - Use semantic HTML5 with `lang="en"` and a viewport meta tag.
  - The page title and `<h1>` must be exactly "Project Pulse".
  - Link `styles.css`.
  - Load the data with `fetch('project-data.json')`.
  - Build one `.project-card` per project, showing `status`, `recentActivity` and `priority` with visible labels.
  - Insert all data with `textContent`, never `innerHTML`.
  - Show an `aria-live` loading message, a clear error message if loading or parsing fails, and an empty message if there are no projects.
  - Check that the `projects` array exists. If a field is missing, show "—" instead of crashing.
- `.vscode/launch.json`: follow the launch settings in the contract exactly.

## Dependencies
- Both Designer and Coder depend on the shared contract above. It's already settled in this plan.
- `app/index.html` depends on the data schema (not on the finished JSON file) and on the class names.
- `app/styles.css` depends only on the class names.
- `.vscode/launch.json` depends only on the `app/` folder and the file name `index.html`.
- Validation (Phase 3) depends on all four files being finished.

## Parallel work decisions
- **Phase 1, Contract (done):** the shared contract above.
- **Phase 2, parallel build:**
  - Designer works on `app/styles.css`.
  - Coder works on `app/project-data.json`, then `app/index.html`, then `.vscode/launch.json`.
  - This can run in parallel because no file has two owners, and the only shared dependency is the contract, which is already fixed.
- **Phase 3, in order:** validation, then fixes, each made only by the owner of the file. Run this phase in order because it needs everything from Phase 2 and its fixes may touch any file.
- If anyone changes a class name or field during Phase 2, stop and update this contract first so the two scopes don't drift apart.

## Validation
1. Static checks (Coder):
   - `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json` both pass.
   - `app/index.html` contains `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity` and `priority`.
   - `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius` and `box-shadow`.
   - `.vscode/launch.json` contains `Run Project Pulse Dashboard` and `index.html`.
2. Launch check: in Run and Debug, choose **Run Project Pulse Dashboard** and press play.
   - The browser should open `http://localhost:5500/index.html` and show the dashboard, not a directory listing.
   - The terminal should show `GET /project-data.json` with a 200 response.
   - Stop the server when done.
3. Layout check (Designer):
   - One card per project, with a badge for every status and every priority.
   - The layout works at about 375px, 768px and 1280px wide, with no horizontal scrolling.
   - You can move through the page with the keyboard and see where the focus is.
4. Error check: temporarily rename the data file, or open `index.html` directly from disk (`file://`). An error message should appear, not a blank page. Restore the file afterwards.

## Edge cases
- `fetch` doesn't work over `file://`. That's why the server is required, and why the page shows an error message in that case.
- Port 5500 may already be in use. Stop any old servers. In Codespaces, port forwarding handles `localhost`.
- Status or priority values outside the allowed lists get a neutral default badge.
- Text from the data is never inserted as HTML.
- Long names or activity text should wrap instead of overflowing the card.

## Open questions
- Should `summary` be required? This plan makes it optional.
- Should cards be sorted, for example by priority? This plan keeps the order from the JSON file.
- Should the launch open in an external browser or the Simple Browser? This plan uses `openExternally`.
