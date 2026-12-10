# Mona's Project Pulse Dashboard — Implementation Plan

## Summary

Build a lightweight, static Project Pulse dashboard that lets contributors scan project owners, status, recent activity, priority or risk, and a short summary. Repository inspection confirms `app/` exists but is empty: this is a greenfield implementation.

## Ordered implementation steps

1. **Planner — research and requirements:** confirm the brief, required project fields, file ownership, dependencies, and acceptance checks.
2. **Designer — propose UI and CSS hooks:** define the information hierarchy, polished first view, responsive behavior, and semantic hooks for the dashboard and project cards.
3. **Coder — implement `project-data.json` and `index.html`:** agree on the data schema first, then build the sample data and accessible HTML that presents it.
4. **Coder — implement `styles.css` and `launch.json`:** style the agreed HTML hooks and configure the VS Code launch target for the app.
5. **Orchestrator — integrate and verify:** check all four files together against the requirements and validation expectations.

## File assignments

- `app/project-data.json` — top-level `projects` array with `name`, `owner`, `status`, `recentActivity`, and `priority`; include a contributor-friendly summary for each project.
- `app/index.html` — dashboard entry point, project content structure, and accessible labels.
- `app/styles.css` — responsive visual system, project cards, badges, hierarchy, and spacing.
- `.vscode/launch.json` — **Run Project Pulse Dashboard** launch configuration that serves from `app/` and opens `index.html`.

## Dependencies

- The agreed data schema informs how `index.html` presents each project.
- HTML structure and CSS hooks inform `styles.css`.
- The launch configuration depends on the app files and must use `${workspaceFolder}/app` as its working directory.
- Orchestrator integration and verification follow completion of all four files.

## Parallel work decisions

- After schema agreement, project data and the HTML shell may proceed in parallel if their field names and hooks are coordinated.
- Design guidance and launch-configuration planning can proceed separately from implementation.
- CSS should wait for the HTML hooks; launch configuration should wait until the app files are runnable.

## Designer responsibilities

Own UI/UX guidance: accessibility, information hierarchy, interaction, responsive layout, project cards, status badges, and priority or risk presentation. Specify clear `.dashboard` and `.project-card` hooks and guide the polished first view.

## Coder responsibilities

Implement all four assigned files with clear, deterministic, testable behavior, following the agreed data schema and design hooks.

## Validation expectations

- Confirm `app/project-data.json` and `.vscode/launch.json` parse as valid JSON.
- Confirm launch configuration uses `${workspaceFolder}/app` as its working directory and opens `index.html`, not a directory listing.
- Open the dashboard and verify the Project Pulse first view appears with project cards, status, and priority information.
- Check responsive layout, keyboard access, readable contrast, and accessible labels.

## Edge cases and open questions

- Keep unknown or newly introduced status and priority values readable and visually distinguishable.
- Ensure long project names, summaries, owner names, and recent-activity text wrap without breaking the card layout.
- Confirm the final status and priority vocabulary, sample projects, and whether summaries are required or optional during schema agreement.
