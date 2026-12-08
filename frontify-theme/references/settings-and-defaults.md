# Settings and Defaults

How to define theme settings, provide sensible defaults, and read them back from components at render time. Settings are how editors configure a theme without touching code — think colors, logos, typography, toggle switches, layout options.

## The round trip at a glance

```
src/settings.tsx          →  Frontify renders sidebar controls
   ↓
Editor adjusts values in sidebar
   ↓
Platform persists and emits context update
   ↓
useSettings<T>(appBridge) →  your component reads templateSettings / templateAssets
```

The same `id` you give a setting block in `settings.tsx` is the key under which its value appears in `templateSettings` (or `templateAssets`, for asset inputs).

## Structure: `defineSettings` + `ThemeSettingsStructureExport`

`ThemeSettingsStructureExport` is an **array of sections** (`SettingsSection[]`, since `@frontify/guideline-themes` 1.1.0). `defineSettings` is just a type helper — it takes a structure and returns it, giving you autocomplete and type-checking.

There are two kinds of section:

- `{ id: 'main', blocks }` — rendered above the accordion with no header. Use at most one per structure.
- `{ id, label, icon?, blocks }` — rendered as a labeled accordion item. `id` must be unique within the structure; `icon` is an optional React element (16px works well).

```tsx
// src/settings.tsx
import {
    type SettingBlock,
    type ThemeSettingsStructureExport,
    defineSettings,
} from '@frontify/guideline-themes';

const logoSettingBlocks: SettingBlock[] = [
    { id: 'logoVisibility', label: 'Visibility', type: 'segmentedControls', /* ... */ },
    { id: 'logoAsset', type: 'assetInput', /* ... */ },
];

export const settingsStructure: ThemeSettingsStructureExport = [
    { id: 'logo', label: 'Logo', icon: <LogoIcon size={16} />, blocks: logoSettingBlocks },
    { id: 'header', label: 'Header', blocks: headerSettingBlocks },
];
```

Each section becomes a collapsible accordion item in the sidebar, in array order. Group related settings under one section; split unrelated settings into multiple sections so editors don't drown in a wall of controls.

**Legacy record form (deprecated).** Older themes export an object keyed by section name (`{ logo: logoSettingBlocks, header: headerSettingBlocks }`). It still works, but `LegacyThemeSettingsStructure` is `@deprecated`: use the array form for new code, and don't convert an existing theme unless the user asks. (A short-lived function form was added and then reverted in `@frontify/guideline-themes` 1.2.0 — the structure is a static array only. JSDoc references to `TranslatableThemeSettingsStructure` point to that removed form.)

## Wiring settings into the theme

Each template variant in `defineTheme` takes its own `settings`. You can reuse the same structure across templates (simple case) or supply different ones:

```tsx
import { defineTheme, defineSettings } from '@frontify/guideline-themes';
import { settingsStructure } from './settings';

export default defineTheme({
    templates: {
        cover:        { default: { component: Theme, settings: defineSettings(settingsStructure) } },
        documentPage: { default: { component: Theme, settings: defineSettings(settingsStructure) } },
        library:      { default: { component: Theme, settings: defineSettings(settingsStructure) } },
    },
});
```

Settings defined for one template are isolated from another template's settings — editors configure each independently unless you deliberately share the structure.

How values are stored:

- **Per guideline and template.** All document pages share the guideline's `documentPage` settings; all library pages share the `library` settings.
- **Per-page overrides.** Editors can override settings on a single document page or library page. A setting the page doesn't override falls back to the guideline's value.
- **Per theme.** Values are keyed by setting id and kept per theme, so switching a guideline to another theme and back restores them.

Every setting you declare here also needs a property in the manifest's `settingsSchema` — see [`settings-schema.md`](settings-schema.md).

## Reading settings at runtime

Inside your component, `useSettings` gives you reactive access to the settings of the template being rendered, **with the current page's overrides already applied**:

```tsx
import { useSettings } from '@frontify/app-bridge-theme';
import type { MyTemplateSettings } from './types';

const { templateSettings, templateAssets } = useSettings<MyTemplateSettings>(appBridge);
```

- `templateSettings` is a `Record<string, unknown>` at the type level; the generic narrows it to your declared shape.
- `templateAssets` is `Record<string, Asset[]>` — values from `assetInput` blocks live here, not in `templateSettings`, because assets are richer objects (preview URL, metadata, multiple files).

Always type the settings shape:

```typescript
// src/types.ts
import type { LinkBlock } from '@frontify/guideline-themes';

export type LogoPageTemplateSettings = {
    logoVisibility: 'show' | 'hide';
    logoLink: LinkBlock<unknown>['value'];
    logoWidth: string;
    logoHeight: string;
};

export type TemplateSettings = {
    cover?: LogoPageTemplateSettings;
    documentPage?: LogoPageTemplateSettings;
    library?: LogoPageTemplateSettings;
};
```

## Defaults — non-negotiable

Every setting needs a default, **and the component must apply it**. The platform applies themes to guidelines that have never been configured, and stored settings are sparse: a setting the editor never set is *missing* from `templateSettings`, even when its block declares a `defaultValue`. Without a fallback in code, the value is `undefined` when your component reads it and most layouts break.

Use both patterns together:

**1. Defaults declared on the block** (what the sidebar shows initially):

```tsx
{
    id: 'logoWidth',
    label: 'Width',
    type: 'input',
    defaultValue: DefaultLogoPageTemplateSettings.logoWidth,
    placeholder: DefaultLogoPageTemplateSettings.logoWidth,
}
```

**2. Defaults as a separate module, merged in the component** (what the theme renders with):

```ts
// src/defaults.ts
import type { LogoPageTemplateSettings } from './types';

export const DefaultLogoPageTemplateSettings: LogoPageTemplateSettings = {
    logoVisibility: 'show',
    logoLink: { link: { link: '' }, openInNewTab: false },
    logoWidth: 'auto',
    logoHeight: 'auto',
    logoX: '0px',
    logoY: '0px',
};
```

Then merge the stored values over the defaults wherever settings are read (ideally in one helper):

```tsx
const settings = { ...DefaultLogoPageTemplateSettings, ...templateSettings };
```

The boilerplate does both: defaults live in `src/defaults.ts` and are referenced from both the settings blocks (`defaultValue`) and helper functions that compute derived values.

## Setting block types (vocabulary)

These are the block types exported from `@frontify/guideline-themes`. Use the block types rather than raw strings so you get completion and type-checking.

| Block | Use for |
|-------|---------|
| `input` | Single-line text input. For numeric/dimensional values, add validation `rules`. |
| `textarea` | Multi-line text. |
| `switch` | Boolean on/off. |
| `checklist` | Multi-select list. |
| `dropdown` | Single-select from a list. |
| `segmentedControls` | Small enum pickers with icons — "Show / Hide", "Left / Center / Right". (`type: 'slider'` is a deprecated alias you may find in existing themes.) |
| `colorInput` | Color picker. Value is `{ red, green, blue, alpha? }`; clearing a `clearable` color saves `null`. Use `rgbObjectToRgbString` to turn it into CSS. |
| `fontInput` | Typography picker (font family, size, weight, color, …) with `choicePresets` and optional hover/active state tabs (`showHoverStateTab`, `showActiveStateTab`). Value is a `FontValue`. |
| `assetInput` | File/image picker. Value lands in `templateAssets`, not `templateSettings`. |
| `link` | URL picker with optional open-in-new-tab. |
| `linkChooser` | More advanced link picker with internal guideline targets. |
| `multiInput` | Groups several inputs on one row. The classic use is width + height, or X + Y offsets. |
| `sectionHeading` | Visual grouping header in the sidebar. Can contain nested `blocks`. |
| `notification` | Static inline info/warning message for the editor. |
| `templateInput` | Stores a template id (`number`). Rarely needed in themes. |
| `legacyAssetInput` | Older asset picker — don't use in new code. |
| `dynamicSettingBlock` | Block whose configuration changes based on other settings. |

Most of these accept the standard fields: `id`, `label`, `info` (tooltip text), `defaultValue`, `show` (conditional visibility callback), `onChange`, plus type-specific fields. `label` and `info` can also be functions of the bundle (sync or async). Lean on the exported types (e.g. `SegmentedControlsBlock`, `AssetInputBlock`) when building blocks — the compiler will tell you which fields are required for each.

## Conditional visibility with `show`

Any block can take a `show(bundle) => boolean` callback. Use this to hide/reveal settings based on other values — the cleanest pattern for progressive disclosure.

```tsx
{
    id: 'logoAsset',
    type: 'assetInput',
    show: (bundle) => bundle.getBlock('logoVisibility')?.value === 'show',
}
```

`bundle.getBlock(id)` reads the current (possibly unsaved) value of another block in the same settings form. Prefer this over duplicating conditional logic in the component.

## `onChange` + utility helpers

Some block types support `onChange(bundle)` to react to user edits — useful for appending units, normalizing input, or cascading changes to other blocks.

The `bundle` passed to `show`, `onChange`, and function-valued `label`/`info` offers:

- `getBlock(id)` — the current (possibly unsaved) `{ value }` of another block, or `null`.
- `setBlockValue(id, value)` — set another block's value programmatically.
- `getAppBridge()` — the `AppBridgeTheme` instance.

Ready-made helpers from `@frontify/guideline-themes`:

- `appendUnit(bundle, settingId, unit = 'px')` — appends a unit to a bare number.
- `presetCustomValue(bundle, segmentedControlsId, inputId, map)` — when a preset is picked in a segmented control, writes the mapped value into a companion custom input.

The boilerplate uses `appendUnit` to auto-append `px` to dimensional inputs:

```tsx
{
    id: 'logoWidth',
    type: 'input',
    defaultValue: 'auto',
    onChange: (bundle) => appendUnit(bundle, 'logoWidth'),
    rules: [numericalOrPixelOrPercentOrAutoRule],
}
```

## Validation with `rules`

`input` and `textarea` accept a `rules` array of validation rules (`Rule<T>`: a `validate` function plus an `errorMessage`). The sidebar won't save a value that fails a rule — keep the manifest `settingsSchema` pattern consistent with them.

`@frontify/guideline-themes` ships common rules: `numericalOrPixelRule`, `numericalOrPercentRule`, `numericalOrPixelOrAutoRule`, `pixelRule`, `betweenPixelRule`, `betweenPercentRule`, `betweenNumericalOrPercentOrAutoRule`, the `minimum*` / `maximum*` families (e.g. `minimumNumericalOrPixelRule(min)`, `maximumNumericalRule(max)`), and `urlRule`. Use these before writing your own. For anything else, keep rules small and composable — the boilerplate puts each custom rule in its own file under `src/helpers/rules/`.

## Organizing complex settings: `sectionHeading` with nested `blocks`

For complex grouped settings (position + size for a logo, for instance), nest blocks inside a `sectionHeading`. This collapses visually in the sidebar and keeps the logical grouping clear:

```tsx
{
    id: 'logoPositionAndSize',
    type: 'sectionHeading',
    label: '',
    show: (bundle) => bundle.getBlock('logoVisibility')?.value === 'show',
    blocks: [
        { id: 'logoSizeMultiInput', type: 'multiInput', blocks: [ /* width + height */ ] },
        { id: 'logoOffsetMultiInput', type: 'multiInput', blocks: [ /* X + Y */ ] },
    ],
}
```

## Platform-provided settings you can't remove

A few sidebar sections are provided by the platform and apply to theme-agnostic components (content area, sections, built-in footer). You cannot hide or remove these, and that's deliberate — they ensure consistency across themes. If a user asks to suppress them, explain that they're part of the baseline and redirect the feature request to Frontify Slack.

Don't reuse their setting ids (for example `contentAreaWidthChoice`) for your own settings: platform settings take precedence. If your layout needs to respect the content area settings, `@frontify/guideline-themes` exports their types — `ContentAreaWidthTemplateSettings`, `ContentAreaPaddingTemplateSettings` (keys `contentArea{Width,Padding}Choice`, `…Custom`, `…CustomEnabled`) and `ContentAreaAlignmentSetting` (`contentAreaAlignmentChoice: 'left' | 'center' | 'right'`) — to add to your template settings type.

Other small utilities exported from `@frontify/guideline-themes`: `merge(classNames)` (joins truthy class names) and `rgbObjectToRgbString(color)`.

## Common patterns

### Typography setting (custom font families)

Expose a `fontInput` setting block and let editors configure typography values. Your theme then applies these styles to navigation items, page titles, pagination UI, and so on. (See the FAQs in the original docs for the full pattern.)

### Asset with fallback

```tsx
const { templateSettings, templateAssets } = useSettings<MyTemplateSettings>(appBridge);
const logoAsset = templateAssets.logoAsset?.[0];  // first uploaded file, or undefined
```

`templateAssets[id]` is always an array. Pull `[0]` for single-asset inputs.

### Visibility-gated pattern

Combine `show` on the block (hides from sidebar when toggle is off) with a conditional render in the component (skips the JSX when there's nothing to display). The two layers aren't redundant — the first keeps the sidebar tidy, the second avoids layout artifacts when defaults change.

## Debugging setting flow

When a setting isn't showing up the way you expect:

1. **Is the `id` consistent?** The id in `settings.tsx` must match the key you read from `templateSettings`. A typo here silently returns `undefined`.
2. **Are you reading from the right record?** Asset inputs go to `templateAssets`, not `templateSettings`.
3. **Is there a fallback in code?** Undefined at render time usually means the setting was never saved and the component doesn't merge defaults — a `defaultValue` on the block alone doesn't put the value into `templateSettings`.
4. **Did you type the generic on `useSettings`?** Without it, `templateSettings` is `Record<string, unknown>` and TypeScript can't help you catch typos.
5. **Is the value overridden on this page?** A page-level override wins over the guideline value; check the page's theme settings in the editor.
6. **Is the value rejected?** If the manifest `settingsSchema` doesn't declare the id (with `unevaluatedProperties: false`) or the value doesn't match, it isn't stored. See [`settings-schema.md`](settings-schema.md).
7. **Is the sidebar section collapsed or filtered?** If the setting exists but you can't see it in the sidebar, check for a `show` callback that evaluates to `false`, or a parent section that hides it.