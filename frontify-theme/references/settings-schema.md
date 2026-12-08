# Theme Settings Schema

How a theme declares which settings it accepts, so Frontify can validate the values
editors and API clients store. The schema lives in `manifest.json` under
`settingsSchema`. Read this file whenever you add, rename, or remove a setting in
`settings.tsx`, or when a setting is rejected in the editor or through the GraphQL
API.

Source: Frontify developer docs → Themes → Reference → *Theme settings schema*.

## 1. Why declare a schema

Frontify validates every theme setting value against the schema before storing it,
both in the guideline editor and through the GraphQL API.

- **Validation in the editor.** Invalid values are rejected instead of being stored.
- **API access.** The GraphQL API only accepts updates for templates the schema
  declares (see [`../SKILL.md`](../SKILL.md) → Handoff, and the `frontify-graphql`
  skill). A template without an entry has no theme schema: its settings aren't
  validated in the editor, and none of them can be changed through the API.
- **Discoverability.** The `settingsSchema` the GraphQL API returns for a guideline
  or page is your schema combined with the platform settings, so API clients know
  which keys and values exist.

## 2. Canonical manifest

The schema is a single JSON Schema (draft 2020-12) with one entry per template
under `properties`:

```json
{
    "appType": "theme",
    "appId": "{YOUR_MARKETPLACE_APP_ID}",
    "settingsSchema": {
        "$schema": "https://json-schema.org/draft/2020-12/schema",
        "type": "object",
        "properties": {
            "cover": {
                "type": "object",
                "properties": {},
                "unevaluatedProperties": false
            },
            "documentPage": {
                "type": "object",
                "properties": {
                    "pageTitleVisibility": { "$ref": "#/$defs/ShowHide" },
                    "pageTitleColor": { "$ref": "#/$defs/Color" }
                },
                "unevaluatedProperties": false
            },
            "library": {
                "allOf": [{ "$ref": "#/$defs/SharedSettings" }],
                "unevaluatedProperties": false
            }
        },
        "$defs": {
            "ShowHide": { "enum": ["show", "hide"] },
            "Color": {
                "type": "object",
                "properties": {
                    "red": { "type": "integer", "minimum": 0, "maximum": 255 },
                    "green": { "type": "integer", "minimum": 0, "maximum": 255 },
                    "blue": { "type": "integer", "minimum": 0, "maximum": 255 },
                    "alpha": { "type": "number", "minimum": 0, "maximum": 1 }
                },
                "required": ["red", "green", "blue"]
            },
            "SharedSettings": {
                "type": "object",
                "properties": {
                    "accentColor": { "$ref": "#/$defs/Color" }
                }
            }
        }
    }
}
```

## 3. Rules for the schema

- **Template keys** are `cover`, `documentPage` and `library`, the same as in
  `defineTheme`. Each describes one settings object.
- **Property names are setting ids.** They must match the `id` of the setting blocks
  in `settings.tsx` exactly. A renamed id in `settings.tsx` without a schema update
  means the new key is rejected (or, without `unevaluatedProperties: false`, stored
  unvalidated).
- **Shared definitions go in the root `$defs`** and are referenced as
  `#/$defs/...`. Share settings between templates with `allOf`.
- **`unevaluatedProperties: false`** on a template rejects settings it doesn't
  declare. Without it, unknown settings are stored as they are. Prefer setting it.
- **Every setting is optional.** Stored settings are sparse: a setting the editor
  never touched is missing. Don't list theme settings under `required`; the theme
  falls back to its defaults in code (Rule V5 in
  [`platform-rules.md`](platform-rules.md)).
- **Describe exactly what the sidebar can save**, as stored by the setting block:
  - Choice blocks (`segmentedControls`, `dropdown`, `checklist`): an `enum` of their
    choice values.
  - Inputs with `rules`: a `pattern` that allows what the rules allow.
  - `colorInput`: an object `{ red, green, blue, alpha? }`. A clearable color
    (`clearable` isn't `false`) saves `null` when cleared, so make it nullable.
  - `switch`: `boolean`. `textarea`/`input`: `string`.
  - `assetInput` values live in `templateAssets`, not in the settings object.
  - `fontInput`, `link`, `multiInput`: objects or tuples matching what the block
    saves. Derive them from the SDK types (`FontValue`, `LinkBlock['value']`, …) and
    keep them in sync when bumping `@frontify/guideline-themes`.
- **Only sidebar settings belong in the schema.** Theme-internal constants that
  editors can't change stay out of it.

## 4. Platform settings — don't reuse their ids

Besides your settings, every template has platform settings that Frontify defines
for the parts it renders, whichever theme is used:

- `cover`: the content area and the footer
- `documentPage`: the content area, sections and their dividers, the footer, and
  the navigation colors
- `library`: the content area, the asset grid and collections, the search bar, and
  the footer

Platform settings take precedence: if your schema declares a setting with the same
id as a platform setting (for example `contentAreaWidthChoice`), the platform's
definition decides which values are valid. Avoid reusing platform setting ids. The
`settingsSchema` returned by the GraphQL API lists all of them.

## 5. The combined schema

For each template, Frontify combines the platform settings and your template schema:

- The two become the branches of an `allOf`.
- The `$defs` of both move to the root, prefixed with `platform.` and `theme.`, so
  `#/$defs/Color` in your schema becomes `#/$defs/theme.Color`.
- Your template's `unevaluatedProperties` (or `additionalProperties`) applies to the
  combined schema.

Your template schema **can't be combined** if it:

- uses a `$schema` other than draft 2020-12,
- uses `$id`, `$dynamicRef`, `$recursiveRef`, or a `$ref` that doesn't point to an
  entry of the root `$defs`,
- constrains platform settings in a way that can't be removed: making one
  `required`, `patternProperties` that match a platform setting id, or keywords that
  constrain all settings (`propertyNames`, `minProperties`, `maxProperties`).

In that case the combined schema only contains the platform settings, and your
template's settings are still validated against your schema as you wrote it.

## 6. Keeping the schema in sync

The CLI reads `manifest.json` as it is; nothing regenerates the schema for you.
Options, from simplest to most robust:

1. **Hand-written schema** — fine for a handful of settings. Review it together with
   every change to `settings.tsx`.
2. **Generated schema** — define the settings types as schemas in code (for example
   zod, inferring the TypeScript types with `z.infer`), generate the JSON Schema
   (`z.toJSONSchema`) with a script, and commit the result into `manifest.json`.
3. **Check in CI** — generate the schema in memory and fail if it differs from the
   committed manifest, plus a unit test that every block id in `settings.tsx` has a
   schema property and vice versa.

`npx @frontify/frontify-cli@latest verify-manifest` checks the manifest against the
Marketplace; `deploy` runs the same server-side validation before uploading.

## 7. Pre-deploy checklist

- [ ] `settingsSchema` uses `"$schema": "https://json-schema.org/draft/2020-12/schema"`.
- [ ] Every template you want validated or API-editable has an entry.
- [ ] Every setting id in `settings.tsx` has a property, and every property has a
      setting.
- [ ] No setting id collides with a platform setting id.
- [ ] No theme setting is `required`; clearable colors are nullable.
- [ ] `$ref`s only point to root `$defs`; no `$id`, `$dynamicRef`, `$recursiveRef`.
- [ ] `verify-manifest` (or `deploy --dryRun`) passes.
