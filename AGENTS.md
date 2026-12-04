# elean docs — instructions for agents

User docs for [elean](https://elean.app), a task and project management app. Mintlify site: MDX pages with YAML frontmatter, navigation in `docs.json`, preview with `mint dev`, check links with `mint broken-links`. The page index at `/llms.txt` is generated from `docs.json`, so every page must be in the navigation.

## Source of truth

Describe the product as it ships today. Check every label, path, and limit in the code before writing it:

- UI labels: `dashboard/src/locales/en.json`. Copy them exactly, including capitalization (**Task Statuses**, **Due Date Reminders**).
- Screens and settings sections: `dashboard/src/App.tsx`, `dashboard/src/config/nav.config.ts`, the settings pages under `dashboard/src/pages/`.
- Behaviour and limits: `api/src`.

## Terminology

- Write "elean" in lowercase in prose.
- Workspace → project → task → subtask. Subtasks are one level deep.
- A project's **Project Key** (2–4 letters) prefixes task IDs: `WEB-42`.
- Statuses belong to a stage: To Do, In Progress, or Done.
- Labels are workspace-wide and scoped to all projects or chosen ones.
- Iris is the AI assistant in the side dock. MCP is for external AI agents.

## Style

- Second person, active voice, one idea per sentence. Sentence case for headings.
- UI elements in bold, with paths as **Workspace Settings → Labels**.
- Code formatting for keys, IDs, commands, and file names.
- Use the existing components: `Steps` for procedures, `AccordionGroup` for troubleshooting, tables for options and plan limits.
- Screenshots: dark theme, fake data only, saved under `images/` and shown with `<Frame>`.
