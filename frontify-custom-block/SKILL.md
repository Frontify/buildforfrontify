---
name: frontify-custom-block
description: >
  Scaffolds, develops, and tests Frontify Content Block extensions — React/TypeScript
  components placed on Brand Guideline pages by editors using the Frontify Brand SDK.
  Loaded by the build-for-frontify orchestrator when the user chooses "custom block",
  or directly when the user asks to modify, debug, or deploy an existing Content Block.
  For NEW Content Block projects, prefer routing through build-for-frontify first — it
  owns the project-bootstrap concerns (Brand SDK prerequisites, Frontify CLI install,
  optional PRD/tasks planning, and the shared resource skills map). Use this skill
  whenever a user mentions Content Blocks, Brand Guidelines blocks, guideline blocks,
  the Brand SDK, @frontify/app-bridge, @frontify/guideline-blocks-settings, or wants
  to create a custom component for Frontify Guidelines.
compatibility: Designed for Claude Code and similar agentic development tools.
metadata:
  author: Frontify
  version: "1.0"
---

# Frontify Custom Block

A **Content Block** is a React/TypeScript component that an editor places onto a Brand
Guideline page in Frontify. Frontify ships 40 built-in blocks (image, text, color palette,
etc.); the Brand SDK lets developers build custom ones for any use case that isn't covered.
Blocks run inside the Frontify host under the AppBridge — they receive an authenticated
session automatically, can read brand/guideline context, and communicate settings back to
the host's sidebar. Blocks can be kept private (visible only within one Frontify environment)
or published to the Frontify Marketplace for others to install.

---

## Before you start — load the orchestrator for new projects

If this is a **new** Content Block (not yet scaffolded), also load
[`../build-for-frontify/SKILL.md`](../build-for-frontify/SKILL.md). It owns the
upstream concerns this skill assumes are handled:

- **Brand SDK prerequisites** — Node ≥ 22.14, React Developer Tools, Frontify
  account / sandbox, WSL 2 on Windows.
- **Frontify CLI install** — install with `npm install -g @frontify/frontify-cli`.
- **Build validation** — run `npx tsc --noEmit` and `npx eslint src` during
  iteration and before deployment.
- **Shared resource map** — when to load `frontify-graphql`, `frontify-deployment`,
  `frontify-fondue`. There is no `frontify-auth-block` skill: blocks have no tokens or
  scopes, and the relevant rules are in the constraints table of
  [references/custom-block-api.md § 8](references/custom-block-api.md#8-constraints-and-limitations).

For an **existing** Content Block project (debugging, extending, deploying), you
can stay in this skill and reach for shared skills via the handoff table at the
bottom.

---

## Gather intent before writing any code

Before scaffolding or writing block code, extract answers to the questions below
from the user's prompt. If something is clearly stated, use it — only ask about
what is genuinely unclear.

| Question | Why it matters |
|----------|---------------|
| What does the block display? (text, image, embed, chart, …) | Determines component structure and which hooks are needed |
| What should editors be able to configure in the sidebar? | Drives the settings schema — types, sections, defaults |
| Does the block show assets from the Frontify DAM? | If yes: add `assetInput` setting + `useBlockAssets` hook |
| Should the block behave differently in edit vs. view mode? | If yes: use `useEditorState` to branch the UI |

Once you have enough context, proceed directly to scaffolding and code — don't ask
for confirmation on every detail.

---

## Project setup

### Prerequisites

| Requirement | Version / Notes |
|-------------|-----------------|
| Node.js | 22.14 or newer (`node --version`) |
| npm / npx | Bundled with Node |
| React Developer Tools | Chrome or Firefox extension — required for HMR |
| Frontify account | Developer Sandbox needed to preview blocks |

### Scaffold a new block

**Never create a Content Block project by hand.** Don't write `package.json`, `tsconfig.json`,
`manifest.json` or `src/*` from scratch, and don't guess dependency names or versions. The CLI
template pins the right Brand SDK and tooling versions; hand-written projects drift from it and
fail `verify-manifest` or the build.

Scaffold only from the Frontify CLI, either interactively (below) or by copying its bundled
templates when there is no TTY:

```bash
npx @frontify/frontify-cli@latest create
```

This launches an interactive prompt. Enter a name, then choose **Block** as the type (the type
prompt comes right after the name and defaults to App, so pressing Enter through the prompts
scaffolds an App). It then generates the full project. Blocks are always scaffolded with CSS
Modules. If the CLI still asks for a styling framework (6.4.4 and older), choose **CSS Modules**.

Or use the `scripts/scaffold.sh` helper in this skill directory, which wraps the CLI call with
prerequisite checking and prints helpful next steps:

```bash
bash scripts/scaffold.sh
```

Both are interactive and need a TTY. When one is available, prefer them.

### Scaffold a new block: non-interactive (agent / CI)

The `create` prompts can't be driven without a TTY (there are no flags for name or type). In a
sandbox, container, or CI agent, copy the CLI's own project template instead. It is the
canonical, tool-maintained source and ships inside the installed `@frontify/frontify-cli` package:

- `templates/content-block-css-modules/`

Install the CLI locally so the path exists (don't rely on the `npx` cache, its path changes), then
copy the template:

```bash
mkdir -p /tmp/frontify-cli && cd /tmp/frontify-cli && npm init -y >/dev/null
npm i @frontify/frontify-cli
cp -R node_modules/@frontify/frontify-cli/templates/content-block-css-modules <path>/<block-name>
```

Then, in the new project:

1. Set `name` in `package.json`.
2. Set `appId` in `manifest.json`. The template ships `"<Your app ID>"` as a placeholder.
3. Add `settingsSchema` to `manifest.json`. The template doesn't include it; see the next section.
4. Create `.gitignore` with these lines. `create` writes it itself because the templates don't
   include one:

   ```
   node_modules
   dist
   .idea
   .vscode
   ```
5. Install and sanity-check:

```bash
cd <block-name>
npm install
npm run typecheck   # tsc --noEmit
```

Copy only from the CLI's templates. Don't write the project files yourself, and don't change the
dependency versions the template pins.

### Canonical `manifest.json`

`manifest.json` holds the Marketplace app ID and the schema for every setting the block stores.
Write this minimum for any new block:

```json
{
    "appId": "<your-app-id-from-the-frontify-marketplace>",
    "settingsSchema": {
        "$schema": "https://json-schema.org/draft/2020-12/schema",
        "type": "object",
        "additionalProperties": false,
        "properties": {
            "title": {
                "type": "string",
                "frontify-translatable": true,
                "frontify-serializable": true,
                "frontify-serialization-index": 1,
                "frontify-api-read": true,
                "frontify-api-write": true
            }
        }
    }
}
```

- `appId` — fill in after registering the block on the Marketplace.
- `settingsSchema` — **required** for any block with settings. Without it the block is not
  translatable, not search-indexed, and returns `null` settings on the public API.
- `properties` is keyed by the setting `id` from `src/settings.ts`, and is **flat** — a setting
  nested inside `switch.on` or `sectionHeading.blocks` still gets a top-level property.
- `frontify-api-read` / `frontify-api-write` — without them a field is **not exposed on the public
  API**.

Full rules and the setting-type mapping: [references/settings-schema.md](references/settings-schema.md).

### Generated structure

What the CLI generates, for orientation only — not a template to recreate by hand:

```
my-block/
├── manifest.json       # Marketplace metadata (appId, settingsSchema)
├── package.json        # Dependencies and npm scripts
├── pnpm-workspace.yaml # pnpm settings
├── tsconfig.json       # TypeScript config (references tsconfig.node.json)
├── tsconfig.node.json  # TypeScript config for tooling files
├── eslint.config.mjs   # Lint config (needed by `npm run lint`)
├── .prettierrc         # Formatting rules
├── .gitignore
├── README.md
└── src/
    ├── index.ts            # Entry point — exports defineBlock({ block, settings })
    ├── Block.tsx           # React component that renders in the Guideline
    ├── settings.ts         # Sidebar settings schema — defineSettings({...})
    ├── style.module.css    # CSS Modules stylesheet
    └── cssModule.d.ts      # Type declarations for *.module.css imports
```

After generation, install dependencies:

```bash
cd my-block
npm install
```

### Verify the scaffold succeeded

```bash
npm run typecheck   # tsc --noEmit; should exit 0 with no TypeScript errors
```

---

## Development workflow

### Start the local dev server

```bash
npm run serve
# or directly via CLI:
npx @frontify/frontify-cli@latest serve --entryPath src/index.ts
```

Default port is **5600**. The serve command supports:

| Option | Default | Description |
|--------|---------|-------------|
| `--entryPath` | `src/index.ts` | Path to entry file |
| `--port` | `5600` | Local web server port |

### Connect to Frontify for preview

1. Navigate to your Frontify Guidelines in the browser.
2. Add the **"Local Block Development"** block to a guideline page.
3. In its settings sidebar, enter the port number (default `5600`).
4. Your block renders live — changes hot-reload via HMR as you save files.

> React Developer Tools must be installed in the browser for HMR to work correctly.

### Hot reload behaviour

- Editing `src/Block.tsx` or other React files triggers instant HMR — the block
  updates without losing settings state.
- Editing `src/settings.ts` (the sidebar schema) requires a page refresh to pick up
  structural changes.
- Stop the server with `Ctrl-C`; restart with `npm run serve`.

---

## Custom block API

The full reference is in [references/custom-block-api.md](references/custom-block-api.md).
Read it when the user is writing block logic, wiring up settings, or asking about a
specific API capability. Here are the high-level concepts:

### Core packages

| Package | Purpose |
|---------|---------|
| `@frontify/guideline-blocks-settings` | `defineBlock`, `defineSettings`, `BlockProps` — the structural entry points |
| `@frontify/app-bridge` | React hooks for settings, assets, editing state, uploads, etc. |

### Block entry point (`src/index.ts`)

```ts
import { defineBlock } from '@frontify/guideline-blocks-settings';
import { ContentBlock } from './Block';
import { settings } from './settings';

export default defineBlock({
    block: ContentBlock,
    settings,
    onBlockCreated: async ({ appBridge }) => { /* optional */ },
    onBlockDeleted: async ({ appBridge }) => { /* optional */ },
});
```

### Block component (`src/Block.tsx`)

The component receives `appBridge` as a prop and uses hooks to read settings, assets,
and editing state:

```ts
import type { FC } from 'react';
import type { BlockProps } from '@frontify/guideline-blocks-settings';
import { useBlockSettings, useEditorState } from '@frontify/app-bridge';

export const MyBlock: FC<BlockProps> = ({ appBridge }) => {
    const [settings, setSettings] = useBlockSettings<MySettings>(appBridge);
    const isEditing = useEditorState(appBridge);
    return <div>{isEditing ? 'Edit mode' : 'View mode'}</div>;
};
```

### Settings schema (`src/settings.ts`)

```ts
import { defineSettings } from '@frontify/guideline-blocks-settings';

export const settings = defineSettings({
    main: [],     // block-type selector
    basics: [],   // core block options
    layout: [],   // positioning and padding
    style: [],    // colors, borders, typography
    security: [], // asset access control
    custom: [],   // optional custom sections (ordered between Style and Security)
});
```

### Settings schema, part 2 — `settingsSchema` in `manifest.json`

`src/settings.ts` and the manifest's `settingsSchema` are a pair. `settings.ts` defines what the
editor sees in the sidebar; `settingsSchema` declares what the platform stores. Change one and you
must change the other.

```json
"properties": {
    "message": {
        "type": "string",
        "frontify-translatable": true,
        "frontify-serializable": true,
        "frontify-serialization-index": 1
    }
}
```

Three rules carry most of the weight:

- **One property per setting, keyed by `id`.** With `additionalProperties: false`, a setting
  missing from the schema can never be saved.
- **Properties are flat.** A setting nested in `switch.on`, `sectionHeading.blocks`, or
  `multiInput.blocks` still gets a **top-level** property. Nesting in `settings.ts` is sidebar
  layout, not storage. `notification` and `sectionHeading` store nothing and need no property.
- **Text settings need marking.** Every `input` and `textarea` holding user copy needs
  `frontify-translatable` and `frontify-serializable`, plus a unique
  `frontify-serialization-index`.

Omitting `settingsSchema` is a Marketplace blocker. See
[references/settings-schema.md](references/settings-schema.md) for the keyword table, the
setting-type mapping, and the pre-submission checklist.

### Key AppBridge hooks

| Hook | Use |
|------|-----|
| `useBlockSettings(appBridge)` | Read/write sidebar setting values |
| `useEditorState(appBridge)` | `true` when the editor has edit mode active |
| `useBlockAssets(appBridge)` | Read/write assets linked to the block |
| `useAssetChooser(appBridge)` | Open the Frontify asset chooser modal |
| `useAssetUpload(appBridge)` | Upload new files to Frontify from the block |
| `useReadyForPrint(appBridge)` | Signal the host that async content is loaded |
| `usePrivacySettings(appBridge)` | Read download-allowed / asset-viewer settings |

See [references/custom-block-api.md](references/custom-block-api.md) for full hook signatures,
all setting types, lifecycle hooks, and constraint details.

---

## Testing

The scaffold does not include a pre-wired unit test setup. For a typical block:

1. **TypeScript compile check** — `npm run typecheck` catches type errors; run it after
   any significant change.
2. **Live preview** — Start the dev server (`npm run serve`) and interact with the
   block in a real Frontify Guidelines page. This is the primary way to verify
   settings changes, asset flows, and edit/view mode behaviour.
3. **Manifest and schema check** — Before publishing, validate the manifest:
   ```bash
   bash scripts/check-settings-schema.sh    # cross-checks settingsSchema against settings.ts
   npx @frontify/frontify-cli@latest verify-manifest
   ```
   `verify-manifest` is the validator that runs at submission time, but it never sees
   `src/settings.ts` and it accepts several schemas that silently do not work. Run the check
   script first, and walk
   [references/settings-schema.md § 10](references/settings-schema.md#10-pre-submission-checklist)
   before submitting.
4. **Marketplace dry-run** — Before publishing, run:
   ```bash
   npx @frontify/frontify-cli@latest deploy --dry-run
   ```
   This validates the bundle without actually publishing.

   If you authenticate with `frontify-cli login`, stop the local dev server first —
   `login` does not work while it is running (see `../frontify-deployment/SKILL.md`).

---

## CSS scoping

A block's styles must not leak into other blocks or the surrounding Guidelines page. A unique
root class is not required.

1. Use CSS Modules (`*.module.css`), as the template does. Class names are hashed, so they can't
   leak. The template's `style.module.css` only defines `.text`, so use `style.text` or add the
   class first. A missing class passes `npm run typecheck` but is `undefined` at runtime.
   ```tsx
   import style from './style.module.css';

   export const ContentBlock = ({ appBridge }: BlockProps) => (
       <div className={style.text}>{/* content */}</div>
   );
   ```

2. Don't write global selectors (`body`, `html`, `:root`, bare element selectors) in the block's CSS.

3. **A block that uses Fondue components imports `@frontify/fondue/components/styles` and wraps
   its tree in `ThemeProvider`**, as Fondue's Setup guide says (see `../frontify-fondue/SKILL.md`).
   Fondue is bundled into the block and its components don't load their own CSS. Without the
   import, the block depends on the host running the same Fondue version and renders unstyled
   when it doesn't.

Imported stylesheets (Fondue, the RTE, `@frontify/guideline-blocks-settings`) are plain global CSS
in `dist/style.css`; CSS Modules doesn't cover them. On deploy, the host confines a block's CSS
with `@scope`, so they don't reach the page. Two consequences:

- `:root`, `html` and `body` rules match nothing inside that scope, so a deployed block gets the
  host's token values, not the ones it bundles.
- `frontify-cli serve` loads the block without that wrapper, so imported preflight styles do reach
  the page during local development.

This is observed host behaviour, not a guarantee. If you add Tailwind or plain CSS by hand and
want your own scoping, Frontify's blocks use a PostCSS helper; see guideline-blocks
[`docs/styling.md`](https://github.com/Frontify/guideline-blocks/blob/main/docs/styling.md) and
`postcss/scope.js`. It scopes only `:root`, class-less selectors and `tw-` classes, so Tailwind
needs `prefix: 'tw-'`. The template is `"type": "module"`, so the config and the helper must
both be CommonJS files ending in `.cjs` (`postcss.config.cjs`, `postcss/scope.cjs`), and the
helper needs `postcss-selector-parser` installed. Set the scope class literally on the block root
and on `ThemeProvider className`.

---

## Handoff to shared resources

Load these companion skills when the work expands beyond block component code:

| Situation | Load |
|-----------|------|
| Auth, reading Frontify data from a block, 3rd-party API calls, scope/permissions questions | [references/custom-block-api.md § 8](references/custom-block-api.md#8-constraints-and-limitations). For Apps: `../frontify-auth-app/SKILL.md` |
| Writing GraphQL for a backend or an App (a block cannot call GraphQL through its bridge) | `../frontify-graphql/SKILL.md` |
| Publishing, CI, versioning, deployment pipeline | `../frontify-deployment/SKILL.md` |
| Building UI with Fondue design system components | `../frontify-fondue/SKILL.md` |
