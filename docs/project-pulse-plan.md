# Project Pulse implementation plan

## Goal

Build a lightweight static dashboard that helps Mona's contributors see each
project's name, owner, status, recent activity, and priority at a glance. The
page should be polished, accessible, responsive, and launchable from VS Code.

## Agent responsibilities

- **Orchestrator:** Owns task breakdown, phase sequencing, disjoint file scopes,
  integration, and final verification. Does not implement the dashboard.
- **Planner:** Researches requirements and repository patterns, identifies
  dependencies and edge cases, and proposes implementation phases. Does not
  write application code.
- **Designer:** Owns `app/styles.css`. Defines the visual hierarchy, card and
  status treatments, responsive behavior, accessibility considerations, and
  the `.dashboard` and `.project-card` styling hooks for the Coder.
- **Coder:** Owns `app/index.html`, `app/project-data.json`, and
  `.vscode/launch.json`. Implements semantic markup and renders cards from the
  project data, follows the Designer's agreed class hooks, and creates a
  deterministic VS Code launch configuration. Keeps the launch file strict
  JSON and validates the implementation.

## Phases and file assignments

1. **Confirm the interface and requirements**
   - **Owner:** Orchestrator, with Planner.
   - Confirm the data contract (`projects` array with `name`, `owner`,
     `status`, `recentActivity`, and `priority`), required visible fields,
     launch behavior, and shared CSS hooks.
   - No application files are changed in this phase.

2. **Create independent foundations in parallel**
   - **Designer — `app/styles.css`:** Create the polished, responsive visual
     system and styles for `.dashboard` and `.project-card`, including
     readable spacing, status and priority distinction, rounded corners, and
     shadows.
   - **Coder — `app/project-data.json`:** Create representative project data
     as valid JSON with a top-level `projects` array. Every project includes
     all five required fields.
   - **Coder — `.vscode/launch.json`:** Add the **Run Project Pulse Dashboard**
     configuration. Run `python3 -m http.server 5500` with its working
     directory set to `${workspaceFolder}/app`; configure `serverReadyAction`
     to open `http://localhost:%s/index.html`.
   - These tasks can proceed in parallel because they have distinct file
     ownership and the data schema and CSS hooks are agreed in Phase 1.

3. **Implement and integrate the page**
   - **Owner:** Coder — `app/index.html`.
   - Create a semantic page with the exact title **Project Pulse**, reference
     `styles.css`, load `project-data.json`, and render a `.project-card` for
     each project inside `.dashboard`.
   - Show each project's name, owner, status, recent activity, and priority.
     Include understandable empty and load-error states rather than a blank
     page if project data is unavailable.
   - This phase depends on the data contract and CSS hooks from Phase 1 and
     integrates the outputs from Phase 2.

4. **Review and validate the integrated app**
   - **Owner:** Orchestrator, with Designer and Coder.
   - Designer reviews visual hierarchy, responsive behavior, and accessibility;
     Coder addresses implementation issues within the assigned files.
   - Run the launch configuration and verify the rendered dashboard before
     reporting completion.

## Dependencies and parallel work

- The project data schema and CSS class hooks are agreed before implementation
  so the Designer and Coder can work without conflicting file edits.
- In Phase 2, the stylesheet and project data can be created in parallel.
  The launch configuration can also be created in parallel; it relies on the
  agreed `app/` path and port, not on page contents.
- `app/index.html` is integrated after the schema and style hooks are known;
  it consumes both the JSON data and CSS.
- End-to-end preview and visual/accessibility review are sequential after all
  four assigned files exist. The Orchestrator resolves integration issues
  without overlapping file ownership.

## Validation expectations

- Confirm all four assigned files exist.
- Parse `app/project-data.json` as JSON and verify it has a top-level
  `projects` array; check every item has non-empty `name`, `owner`, `status`,
  `recentActivity`, and `priority` values.
- Review `app/index.html` for the exact title, stylesheet reference, data load,
  semantic structure, and rendering of project cards with all required fields.
  Check that empty data and a failed data load produce useful feedback.
- Review `app/styles.css` for `.dashboard` and `.project-card`, rounded card
  corners, shadows, readable contrast and spacing, and a responsive layout.
  Check that status and priority remain distinguishable without relying only
  on color.
- Parse `.vscode/launch.json` as strict JSON. Verify the configuration name,
  command, `${workspaceFolder}/app` working directory, and server-ready URL
  that opens `/index.html`, not the server's directory listing.
- Use **Run Project Pulse Dashboard** in VS Code. Confirm the browser opens
  the dashboard, displays project cards and their required information, and
  remains usable at a narrow viewport. Stop the preview server after testing.
- The brief calls for a static app and defines no package or build step; avoid
  adding a framework or dependencies solely for validation.

## Assumptions and open questions

- The brief does not provide production project records, so the data file will
  use representative sample projects unless Mona supplies real records.
- No extra JavaScript or build file is assigned; page behavior should remain
  self-contained in `app/index.html` unless the Orchestrator approves a scope
  change.
- The specified preview port is `5500`; if it is already occupied, report the
  conflict rather than silently launching on a different port.
