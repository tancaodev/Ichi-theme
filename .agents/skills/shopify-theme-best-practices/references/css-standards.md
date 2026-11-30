# CSS Standards

Ichi uses **modern vanilla CSS + CSS custom properties**. There is no CSS framework and no CSS build step: the files in `assets/` and the `{% stylesheet %}` / `{% style %}` tags in Liquid are what ships.

---

## 1. Where CSS lives

| Layer | Location | Loaded | Use for |
| :--- | :--- | :--- | :--- |
| Global tokens | `snippets/css-variables.liquid` (`{% style %}`, rendered in `layout/theme.liquid`) | Every page, inline | `:root` custom properties driven by **theme settings** (colors, fonts, radius, page width, spacing) |
| Critical base | `assets/critical.css` | Every page, preloaded | Reset, base typography, layout primitives (`.page-width`, grid/stack helpers), utility classes such as `.visually-hidden` |
| Component | `{% stylesheet %}` inside the block / snippet / section | Every page (Shopify bundles all `{% stylesheet %}` tags into one file) | Small or widely used blocks and snippets |
| Section-specific | `assets/sc_<name>.css`, loaded with `{{ 'sc_<name>.css' \| asset_url \| stylesheet_tag }}` inside the section | Only when the section is on the page | Large sections, or sections used on few templates (product media, cart drawer, facets…) |
| Per-instance values | `{% style %}` inside the block/section, scoped by `#id` | Inline, per instance | CSS custom properties from **block/section settings** (padding, gap, colors per instance) |

Rules:
- `{% stylesheet %}` is **not** per page: everything in it ships on every page. If a component is heavy and only appears on a few templates, use a section asset file instead.
- `{% stylesheet %}` and `{% javascript %}` cannot contain Liquid. Put setting-driven values in a `{% style %}` tag as custom properties, and read them in the static CSS.
- Do not add a new global stylesheet for one component. Do not duplicate rules between `critical.css` and components.

---

## 2. Custom properties

- **Settings → variables, static CSS → reads variables.** Liquid only outputs custom properties; selectors and declarations stay static.
  ```liquid
  {% style %}
    #{{ block_id }} {
      --heading-margin-block: {{ block.settings.margin }}px;
    }
  {% endstyle %}
  ```
  ```css
  .heading { margin-block: var(--heading-margin-block, 0); }
  ```
- **Naming:** `--<component>-<property>` for component variables (`--icon-size`, `--social-radius`). Global tokens use:
  - Colors & layout: `--color-background`, `--color-foreground`, `--color-accent`, `--color-heading`, `--page-width`, `--page-margin`, `--radius-main` / `-small` / `-x-small` / `-2x-small`.
  - Fonts (Skeleton style): `--font-<role>--<prop>` (`--font-body--family`, `--font-heading--family`, `--font-heading--weight`, `--font-highlight--family`).
  - Type scale: `--<style>-font-size` / `-line-height` / `-letter-spacing` / `-font-weight` / `-text-transform` (`display`, `h1`–`h6`, `subheading`, `paragraph`, `description`, `label`).
- **Colors are full values** (`#rrggbb`, `rgb()`), not the Dawn `r, g, b` triplet. For opacity use `color-mix()`:
  ```css
  border-color: color-mix(in srgb, var(--color-foreground) 15%, transparent);
  ```
  Never write `rgba(var(--color-foreground), 0.15)`.
- Always give `var()` a sensible fallback when the variable comes from an optional setting.

---

## 3. Modern CSS features (use them)

All of these are supported by the browsers the Theme Store requires:
- **Nesting** for component states and children, kept shallow (max 2–3 levels).
- **`@layer`** in `critical.css` (`@layer reset, base, layout;`) so unlayered component CSS (`{% stylesheet %}`, section assets) and utilities win over defaults without extra specificity.
- **`:has()`, `:is()`, `:where()`** instead of JS for parent/state styling. Use `:where()` to keep reset/base specificity at zero.
- **Logical properties** (`margin-block`, `padding-inline`, `inset-inline-start`) for RTL support.
- **`clamp()`** for fluid type/spacing; **container queries** (`@container`) for blocks whose layout depends on their slot rather than the viewport.
- **`color-mix()`** for tints and transparency.

---

## 4. Selectors and specificity

- Scope every component under its root class (`.icon-block .icon-block__media`). BEM-style class names: `.block`, `.block__element`, `[data-variant='x']` for variants driven by settings.
- Use `data-*` attributes (from settings) for variants instead of generating class names in Liquid.
- No `!important` (except utilities such as `.visually-hidden`), no ID selectors in static CSS (IDs only in `{% style %}` to scope per-instance variables).
- Do not add `div:empty { display: none }` or similar global rules that hide merchant content.

---

## 5. Units and breakpoints

- **Design frames: 1920px desktop, 393px mobile. Root font-size is fluid, `1rem = 16px` at both frames.** Write sizes in `rem` as `px-in-design / 16` (a 24px heading is `1.5rem`). Settings entered in px are converted the same way in Liquid: `{{ settings.x | divided_by: 16.0 }}rem`.
  - The root rule lives in `assets/critical.css` only; components never set `html` font-size:

    | Viewport | Root font-size |
    | :--- | :--- |
    | ≥ 1920px | `100%` (16px) |
    | 992–1919px | `clamp(75%, 100vw * 16 / 1920, 100%)` (12 → 16px) |
    | ≤ 991.98px | `clamp(87.5%, 100vw * 16 / 393, 112.5%)` (14 → 18px, 16px at 393) |

  - Limits are in `%`, never `px`, so the visitor's browser font-size preference still applies (WCAG 1.4.4). The caps avoid tiny text on small laptops and oversized text on tablets.
  - Line-height and letter-spacing in `em` (unitless line-height is fine) so they follow the font size.
  - Global responsive tokens (typography, radius, section padding, social sizes) are **mobile-first**: mobile values are output on `:root` and desktop values override them in `@media screen and (min-width: 992px)`. Per-instance variables use `-mobile` for the mobile base and the bare token on desktop (`--heading-font-size-mobile` → `--heading-font-size` from `992px`).
- **Breakpoints** (desktop / mobile split at 992px):
  ```css
  @media screen and (max-width: 991.98px) { /* mobile + tablet */ }
  @media screen and (min-width: 992px)    { /* desktop */ }
  ```
  Use these two values only; do not introduce 750px/990px queries. Container queries are fine for slot-dependent layouts.
- Use `px` for borders/hairlines, `rem` for type and spacing, `%`/`fr`/`min()` for layout.

---

## 6. Spacing: padding, margin, gap

Spacing has three levels. Each level only sets what the level above cannot know.

| Level | Source | Variables |
| :--- | :--- | :--- |
| Global | Theme settings, output on `:root` by `css-variables` and `section_variables` | `--page-margin`, `--section-spacing`, `--section-gutter`, `--section-margin-inline`, `--section-margin-block-edge`, `--section-padding-block-start` / `-block-end` / `-inline-start` / `-inline-end`, `--paragraph-spacing` |
| Section | Section settings, output per instance by `css_var_padding` | `--<prefix>-padding-<side>` and `-mobile` |
| Block | Block settings, output per instance by `css_var_margin` (and `css_var_padding` when the block has a background or border) | `--<prefix>-margin-<side>` and `-mobile` |

### Which property to use

- **`gap`** for the space between siblings in a flex or grid container. Do not space siblings with margins on the children.
- **`padding`** for the space inside a section or a block that has its own background, border or radius.
- **`margin`** only for a merchant-set offset on one block. Static CSS does not add margins to a component's root, so blocks compose without double spacing.
- The space between sections belongs to the layout (`--section-spacing` in `critical.css`), never to a section's own margin.

### Per-instance helpers

`css_var_padding` and `css_var_margin` read settings named by a prefix and output custom properties inside the instance's `{% style %}` rule:

```liquid
{% style %}
  #{{ block_id }} {
    {% render 'css_var_margin', component_settings: block.settings, prefix: 'heading' %}
  }
{% endstyle %}
```

- Setting ids: `<prefix>_margin_top|right|bottom|left` in px, converted to `rem` (`/ 16`) by the helper.
- Optional `<prefix>_margin` checkbox: while it is off the helper outputs nothing, so the static CSS must carry a fallback.
- Mobile: `<prefix>_margin_custom_mobile` switches to the `_mobile` setting ids. While it is off, the `-mobile` variables repeat the desktop values, so mobile inherits desktop without extra CSS.
- Padding follows the same contract with `_padding` in place of `_margin`.

Static CSS reads the `-mobile` variables as the base and the bare variables from `992px`:

```css
.heading {
  margin: var(--heading-margin-top-mobile, 0) var(--heading-margin-right-mobile, 0)
    var(--heading-margin-bottom-mobile, 0) var(--heading-margin-left-mobile, 0);

  @media screen and (min-width: 992px) {
    margin: var(--heading-margin-top, 0) var(--heading-margin-right, 0)
      var(--heading-margin-bottom, 0) var(--heading-margin-left, 0);
  }
}
```

Rules:
- **Fallbacks:** a block falls back to `0`. A section falls back to the global section padding, so a section without its own values still follows the theme setting: `padding-block-start: var(--<prefix>-padding-block-start, var(--section-padding-block-start))`.
- **Margin sits on the element that carries the width** (the one with `block.shopify_attributes`). `css_var_layout` subtracts `--<prefix>-margin-left|right` from "fill" and pixel widths, so margin on an inner element breaks the width.
- **No new spacing helper per component.** If a component needs padding or margin settings, use the two helpers with a new prefix.
- **Do not add a setting for every gap.** Internal spacing of a component (icon to label, title to text) is static `rem` or `em` from the design. Add a setting only when a preset needs a different value.

### Logical properties

- Hard-coded spacing in static CSS always uses logical properties (`margin-block-start`, `padding-inline`), never `-left` / `-right`.
- New settings and variables use logical sides, as the global section padding does: `<prefix>_padding_block_start`, `--<prefix>-padding-block-start`.
- `css_var_padding` and `css_var_margin` still use physical sides (`top|right|bottom|left`). Keep one component consistent: read physical variables with the physical shorthand, as above. Do not map `left` to `inline-start` in the CSS alone, because the merchant's "Left" value would then flip in RTL. Moving a helper to logical sides means renaming the setting ids, the locale keys and the values stored in `templates/*.json` in the same change.

### Values

- Defaults and the spacing scale come from the Ichi Figma design system. Other themes may be read to understand a mechanism; their values, defaults and setting groups are not copied.
- Mobile values are designed at the 393 frame, not derived by dividing desktop values.

---

## 7. Shipping and performance

- **Do not minify** theme CSS. Theme Store requirements forbid minified `.css`/`.js` in the theme (except third-party libraries). Shopify's CDN serves assets compressed; measure Lighthouse on the theme as shipped.
- Keep `critical.css` small: only what is needed above the fold on every template.
- Fonts via `font_face` with `font_display: 'swap'`; preload only the base variant.
- Prefer `transform`/`opacity` for animation; respect `prefers-reduced-motion`.
