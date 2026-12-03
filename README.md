# Bryntum Skills

Agent skills for working with [Bryntum](https://bryntum.com) components — Scheduler (incl. the former Scheduler Pro), Gantt, Calendar, Grid, and TaskBoard. Compatible with Claude Code and Codex.

The skills serve both 8.0 and 7.x apps from this one `main` branch: the base `bryntum` skill detects the version from the app's `package.json`, and every skill with 7.x differences points to that check and loads its own `references/v7.md` for a 7.x app. A `SKILL.md` describes 8.0. On 8.0 every package is `@bryntum/<product>-<tier>`; the Community tier needs no license key, while the Core and Enterprise tiers run as a 14-day trial until a key is set.

## Skills

### `bryntum` _(required)_

The base skill. Covers the version check, workspace and product identification, tiers and the license key, package installation (`@bryntum/<product>-<tier>`) and CSS styling, docs lookup via MCP, data loading rules, product-specific component defaults, sizing, and output verification. Always install this one — the framework and CRUD skills build on it.

### `bryntum-react`

React-specific patterns: `<BryntumXxx>` component from `@bryntum/<product>-react-<tier>`, Core widgets from `@bryntum/core-react-<tier>`, JSX config props, `useRef` for instance access, and StrictMode double-mount handling.

### `bryntum-angular`

Angular-specific patterns: `<bryntum-xxx>` selector, `[prop]="..."` template binding, standalone component setup with `BryntumCoreModule` next to the product module, and how to separate Bryntum config from Angular's own `app.config.ts`.

### `bryntum-vue`

Vue patterns (`@bryntum/<product>-vue-<tier>`, no `-vue-3`): `<bryntum-xxx>` component, `v-bind` config spreading, and typing config objects as `BryntumXxxProps` for type-safe binding.

### `bryntum-vanilla`

Vanilla JS patterns: direct class import from `@bryntum/<product>-<tier>` (Core helpers from `@bryntum/core-<tier>`) and instantiation with `appendTo`.

### `bryntum-crud`

Backend persistence patterns: the project as CrudManager (`loadUrl`/`syncUrl`; Scheduler, Gantt, Calendar, TaskBoard) and AjaxStore (Grid), phantom ID handling, partial sync, and common data gotchas.

### `bryntum-drag-and-drop`

How to implement drag and drop from a grid onto a Scheduler or Gantt.

### `bryntum-theming`

Theme catalog (family sheets and light/dark variants), choosing a theme to match the host app (Material / Fluent), and light/dark switching via `color-scheme`, `DomHelper.colorScheme` and `DomHelper.setTheme()`.

### `bryntum-styling`

Custom event bar styling for Scheduler (`eventRenderer` layouts, event bar DOM structure, padding CSS variables, sticky content) and widget `rendition` variants for buttons, text fields and tooltips, plus the form look. Depth lives in `references/`.

### `bryntum-editor`

Customizing the built-in event/task editor — which editor each tier uses (`eventEdit`, `taskEdit`, Gantt Community's `basicTaskEdit`), adding/removing fields and tabs, and the supported way to swap in a fully custom dialog.

### `bryntum-extjs-migration`

Migrating Ext JS apps fully off Ext JS to Bryntum 8 or 7.x (vanilla JS, React, Angular or Vue): legacy Ext Scheduler / Gantt (`Sch.*`, `Gnt.*`), existing Bryntum widgets whose Ext shell is to be removed, and plain Ext grids and tree grids. To keep Ext JS and embed a Bryntum widget, use `bryntum-extjs-wrapper`. Covers Ext → Bryntum API mappings, data migration and verification, plus the Ext idioms that fail silently in Bryntum code (`store.first()`, `down()`, `xtype`, `dataIndex`, `Ext.*`).

### `bryntum-extjs-wrapper`

Embedding a Bryntum widget inside an Ext JS app that stays on Ext JS (Modern or Classic toolkit), the common case and the easiest path off an old Ext widget: generates a self-contained `Ext.define` component that adopts the Ext element as the widget's element, discovers the Bryntum configs and properties at runtime (`$meta.configs` + prototype setters) instead of a hardcoded list, gives each a `getXxx()`/`setXxx()` for Ext configs and ViewModel `bind`, lets Ext win name clashes (Bryntum values go in `widgetConfig`), maps Ext JS names to Bryntum ones, relays Bryntum events as Ext events and handles sizing and destroy. To remove Ext JS altogether use `bryntum-extjs-migration`.

### `bryntum-features`

Concept-to-feature lookup: what a user asks for in plain language ("shade 11:00-13:00 as lunch", "grey out weekends", "a totals row", "export to Excel", "swimlanes", "critical path") mapped to the built-in feature that does it and the tier it needs, plus the commonly invented APIs that don't exist.

### `bryntum-migrate`

Upgrading an existing Bryntum app to a newer version: detects installed and target versions, gathers the ordered upgrade guides / what's-new / changelogs across the product and the products it inherits from, cross-references them with your code, writes a migration plan you approve, then applies it (including the v6 → v7 CSS codemod and the 7.x → 8.0 tier package rename) and verifies the build.

### `bryntum-report-issue`

Filing a Bryntum bug report, regression or feature request as a GitHub issue in `bryntum/bryntum`, for every tier: checks the docs, the changelog and existing issues first, writes a runnable test case with synthetic data, reproduces the bug itself (preferably in one of Bryntum's online demos) and captures a screenshot or short video when it can drive a browser, follows Bryntum's issue templates, and scrubs secrets and private data. The user reviews the exact text; after their OK the agent files it with `gh`. Vulnerabilities go privately to security@bryntum.com instead.

---

## Installation

At minimum, install `bryntum` plus the skill for your framework.

### Easiest: the `skills` CLI

Run this in your project folder. The CLI detects your agents and lets you choose skills:

```bash
npx skills add bryntum/skills
```

### Manual install

Or copy the skills you need into your agent's skills folder with `degit`.

#### Claude Code

Skills live in `.claude/skills/` (project-local). Use `~/.claude/skills/` instead to install them globally for all projects.

**Install all skills at once:**

```bash
npx degit bryntum/skills/bryntum .claude/skills/bryntum
npx degit bryntum/skills/bryntum-react .claude/skills/bryntum-react
npx degit bryntum/skills/bryntum-angular .claude/skills/bryntum-angular
npx degit bryntum/skills/bryntum-vue .claude/skills/bryntum-vue
npx degit bryntum/skills/bryntum-vanilla .claude/skills/bryntum-vanilla
npx degit bryntum/skills/bryntum-crud .claude/skills/bryntum-crud
npx degit bryntum/skills/bryntum-drag-and-drop .claude/skills/bryntum-drag-and-drop
npx degit bryntum/skills/bryntum-theming .claude/skills/bryntum-theming
npx degit bryntum/skills/bryntum-styling .claude/skills/bryntum-styling
npx degit bryntum/skills/bryntum-editor .claude/skills/bryntum-editor
npx degit bryntum/skills/bryntum-extjs-migration .claude/skills/bryntum-extjs-migration
npx degit bryntum/skills/bryntum-extjs-wrapper .claude/skills/bryntum-extjs-wrapper
npx degit bryntum/skills/bryntum-features .claude/skills/bryntum-features
npx degit bryntum/skills/bryntum-migrate .claude/skills/bryntum-migrate
npx degit bryntum/skills/bryntum-report-issue .claude/skills/bryntum-report-issue
```

**Install individually** (e.g. React only):

```bash
npx degit bryntum/skills/bryntum .claude/skills/bryntum
npx degit bryntum/skills/bryntum-react .claude/skills/bryntum-react
```

#### Codex

Skills live in `.agents/skills/` (project-local). Use `~/.agents/skills/` instead to install them globally for all projects.

**Install all skills at once:**

```bash
npx degit bryntum/skills/bryntum .agents/skills/bryntum
npx degit bryntum/skills/bryntum-react .agents/skills/bryntum-react
npx degit bryntum/skills/bryntum-angular .agents/skills/bryntum-angular
npx degit bryntum/skills/bryntum-vue .agents/skills/bryntum-vue
npx degit bryntum/skills/bryntum-vanilla .agents/skills/bryntum-vanilla
npx degit bryntum/skills/bryntum-crud .agents/skills/bryntum-crud
npx degit bryntum/skills/bryntum-drag-and-drop .agents/skills/bryntum-drag-and-drop
npx degit bryntum/skills/bryntum-theming .agents/skills/bryntum-theming
npx degit bryntum/skills/bryntum-styling .agents/skills/bryntum-styling
npx degit bryntum/skills/bryntum-editor .agents/skills/bryntum-editor
npx degit bryntum/skills/bryntum-extjs-migration .agents/skills/bryntum-extjs-migration
npx degit bryntum/skills/bryntum-extjs-wrapper .agents/skills/bryntum-extjs-wrapper
npx degit bryntum/skills/bryntum-features .agents/skills/bryntum-features
npx degit bryntum/skills/bryntum-migrate .agents/skills/bryntum-migrate
npx degit bryntum/skills/bryntum-report-issue .agents/skills/bryntum-report-issue
```

**Install individually** (e.g. React only):

```bash
npx degit bryntum/skills/bryntum .agents/skills/bryntum
npx degit bryntum/skills/bryntum-react .agents/skills/bryntum-react
```

## Requirements

- [Claude Code](https://claude.ai/code) or [Codex](https://openai.com/codex/)
