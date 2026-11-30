---
name: direction-aware-sizing
description: Guide for the direction-aware flex sizing system. Use this skill when working with master-css-width, master-css-height, master-css-direction, or master-css-layout helpers, or when adding/modifying blocks that live inside flex containers.
---

# Direction-Aware Flex Sizing System

> **CHƯA ĐIỀU CHỈNH CHO ICHI.** Bản sao nguyên văn từ bear-theme (2026-11-30). Các file `master-css-*`, `panel-*`, `snip_st` chưa tồn tại trong Ichi (Ichi dùng `css_var_layout`, `css_var_margin`, `css_var_padding`). Chỉ đọc để tham khảo cơ chế, không làm theo tên file/biến cho tới khi skill này được viết lại.

## When to Use This Skill

Use this skill when:

- Adding `master-css-width`, `master-css-height`, or `master-css-direction` to a snippet
- Creating a new block that will be placed inside a flex container (group, tabs, testimonial, etc.)
- Modifying sizing behavior of an existing block
- Debugging flex layout issues where width/height isn't behaving as expected

---

## Architecture

Child blocks declare **what kind of size they want** via data attributes. The parent container's flex direction determines which axis those values apply to.

```
Container (data-direction="row"|"column")
  └─ Child (data-width="fit|fill|percent|pixel", data-height="...")
       └─ Flex rules translate intent → flex shorthand
```

### Four Files

| File                          | Role                                                                                                                           |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `master-css-direction.liquid` | Sets `data-direction` on parent + ships flex rules in `{% stylesheet %}`                                                       |
| `master-css-layout.liquid`    | Extended direction helper — outputs direction + alignment + justify-content CSS vars (panel files only, no attribute mode)      |
| `master-css-width.liquid`     | Outputs `data-width`/`data-width-mb` on child elements (attribute mode) OR `--prefix-size-width` CSS vars + aliases (CSS mode) |
| `master-css-height.liquid`    | Same pattern for height                                                                                                        |

> **KEY RELATIONSHIP**: `master-css-layout` is a superset of `master-css-direction` in CSS mode — it outputs the same `--prefix-direction` vars plus alignment and justify-content vars. However, `master-css-layout` has **no attribute mode**. Containers that use `master-css-layout` in their panel file **must also** render `master-css-direction` with `get_attribute: true` in their snip file to output `data-direction` / `data-direction-mb` HTML attributes.

---

## Dual Mode System

Each helper has **two modes** controlled by the `get_attribute` parameter:

### CSS mode (default) — use in `{% style %}` blocks (panel files)

```liquid
{% render 'master-css-width', prefix: 'btn', snip_st: snip_st, mb_key: 'appearance' %}
```

Outputs: `--btn-size-width: ...;`, `--btn-size-max-width: ...;` and also generic aliases `--_size-w: var(--btn-size-width);` etc.

### Attribute mode — use in HTML elements (snip files)

```liquid
{% render 'master-css-width', prefix: 'btn', snip_st: snip_st, mb_key: 'appearance', get_attribute: true %}
```

Outputs: `data-width="fill"`, `data-width-mb="percent"` as HTML attributes.

> **IMPORTANT**: The parameter is **singular**: `get_attribute: true`, NOT `get_attributes`.

---

## Data Attributes Reference

### Container

| Attribute           | Values          | Helper                                                              |
| ------------------- | --------------- | ------------------------------------------------------------------- |
| `data-direction`    | `row`, `column` | `master-css-direction` (attribute mode, also for `master-css-layout` containers) |
| `data-direction-mb` | `row`, `column` | Same                                                                |

### Child

| Attribute        | Values                            | Helper              |
| ---------------- | --------------------------------- | ------------------- |
| `data-width`     | `fit`, `fill`, `percent`, `pixel` | `master-css-width`  |
| `data-width-mb`  | `fit`, `fill`, `percent`, `pixel` | Same                |
| `data-height`    | `fit`, `fill`, `percent`, `pixel` | `master-css-height` |
| `data-height-mb` | `fit`, `fill`, `percent`, `pixel` | Same                |

### Height terminology and viewport-specific Full values

The standard `fill` contract is parent-relative: `--size-fill` is `100%`, and flex-axis rules use the space supplied by the containing layout. It does not normally mean viewport height.

A small set of sticky/full-height features uses the merchant-facing word **Full** for a different contract: the available viewport height after header, topbar, section-gap, page-margin, and related sticky offsets are deducted. These component-owned values use the stored enum `full`; ordinary parent-relative **Fill** and the shared `data-height="fill"` flex contract remain unchanged. Sticky Content and Article V2 normalize legacy saved `fill` values to `full` before emitting component state.

Before changing a height setting that uses `full`, legacy `fill` normalization, `data-sticky-viewport-height`, `--sticky-viewport-height`, or `--sticky-viewport-static-fill-height`, read [Viewport-relative Full settings and legacy Fill exceptions](references/viewport-relative-fill-exceptions.md). That reference is the complete current inventory and migration boundary. Update it whenever a viewport-relative height choice is added, removed, or renamed; do not infer that every `fill` value is viewport-relative.

---

## Flex Rules (in master-css-direction.liquid)

Rules use **direct child selectors** (`& >`) — only immediate children are affected.

### `data-direction="row"` → width drives flex

| `data-width` | `flex`                | Behavior                 |
| ------------ | --------------------- | ------------------------ |
| `fit`        | `0 0 auto`            | Shrink-wrap to content   |
| `fill`       | `1 1 0%`              | Grow to fill space       |
| `percent`    | `0 1 var(--_size-w)`  | Fixed % basis            |
| `pixel`      | `0 1 var(--_size-mw)` | Fixed px max-width basis |

### `data-direction="column"` → height drives flex

| `data-height` | `flex`               | Behavior               |
| ------------- | -------------------- | ---------------------- |
| `fit`         | `0 1 auto`           | Shrink-wrap to content |
| `fill`        | `1 1 auto`           | Grow to fill space     |
| `percent`     | `0 1 var(--_size-h)` | Fixed % basis          |
| `pixel`       | `0 1 var(--_size-h)` | Fixed px basis         |

Mobile rules mirror desktop using `-mb` suffixed attributes inside `@media (max-width: 991px)`.

---

## Generic Alias Variables

Aliases bridge prefix-specific vars to the generic names that flex rules consume:

| Alias           | Maps to                             |
| --------------- | ----------------------------------- |
| `--_size-w`     | `var(--{prefix}-size-width)`        |
| `--_size-mw`    | `var(--{prefix}-size-max-width)`    |
| `--_size-w-mb`  | `var(--{prefix}-size-width-mb)`     |
| `--_size-mw-mb` | `var(--{prefix}-size-max-width-mb)` |
| `--_size-h`     | `var(--{prefix}-size-height)`       |
| `--_size-h-mb`  | `var(--{prefix}-size-height-mb)`    |

### Where aliases come from

1. **Automatic** — `master-css-width` / `master-css-height` output them at the bottom when in CSS mode
2. **Manual** — Panel files define them when the helper isn't used (special cases)

---

## Implementation Checklist for New Blocks

When adding a new block to the flex sizing system:

### 1. Snip file — child sizing (HTML attributes)

Add `get_attribute: true` renders to the outer `<div>`:

```liquid
<div
  id="{{ snip_id }}"
  class="my-block"
  {% render 'master-css-width', prefix: 'myprefix', snip_st: snip_st, mb_key: 'layout', get_attribute: true %}
>
```

### 1b. Snip file — container direction (HTML attributes)

If this block is a **flex container** (uses `master-css-layout` in its panel), add `data-direction` attributes to the container element:

```liquid
<div
  class="my-container-inner"
  {% render 'master-css-direction',
    prefix: 'myprefix',
    snip_st: snip_st,
    force_vertical_on_mb: true,
    get_attribute: true
  %}
>
```

> `master-css-direction` shares the same direction resolution logic as `master-css-layout` — it's a simpler version. Use `master-css-direction` with `get_attribute: true` in the snip, and `master-css-layout` (CSS mode) in the panel.

If the block also has height settings and lives inside a column container:

```liquid
  {% render 'master-css-height', prefix: 'myprefix', snip_st: snip_st, mb_key: 'layout', get_attribute: true %}
```

### 2. Panel file (CSS variables)

The same helper is already called in the panel's `{% style %}` block (without `get_attribute`) — this outputs both the prefix vars AND the aliases automatically. No extra work needed unless it's a special case.

### 3. Special cases — manual aliases

If the panel doesn't use `master-css-width` for some code path, add aliases at the bottom of the `{% style %}` block:

```liquid
/* Size Aliases */
--_size-w: var(--myprefix-size-width);
--_size-mw: var(--myprefix-size-max-width);
--_size-w-mb: var(--myprefix-size-width-mb);
--_size-mw-mb: var(--myprefix-size-max-width-mb);
```

### 4. Always-fill blocks

For blocks that are always 100% width, hardcode:

```liquid
data-width="fill"
data-width-mb="fill"
```

### 5. Fallback CSS

Keep explicit `width`/`max-width`/`height` CSS in panel `{% stylesheet %}` blocks as **safe fallbacks**. They apply when the block is NOT inside a flex parent.

---

## Common Parameters

| Parameter              | Description                                                              | Default   |
| ---------------------- | ------------------------------------------------------------------------ | --------- |
| `prefix`               | Setting key prefix (e.g. `'btn'`, `'grp'`)                               | `'block'` |
| `snip_st`              | Settings object                                                          | required  |
| `mb_key`               | Mobile override key group (e.g. `'size'`, `'layout'`, `'appearance'`)    | `'size'`  |
| `get_attribute`        | `true` = output HTML data attributes, `false`/nil = output CSS variables | `nil`     |
| `always_fill_on_mb`    | Force `fill` on mobile (width only)                                      | `false`   |
| `always_fit_on_mb`     | Force `fit` on mobile (height only)                                     | `false`   |
| `force_vertical_on_mb` | Force `column` direction on mobile (direction only)                      | `nil`     |

---

## Known Special Cases

- **A component's own `max-width` on a Fit child of a column.** The helper sets `[data-direction='column'] > [data-width='fit'] { min-width: 0; max-width: 100% }` (and the `-mb` twin), two attributes of specificity, outside any media query for the desktop attribute. A block that caps a Fit child itself (Specifications › Labels / Values › Maximum width) must use a selector with one more class (`.spec-row > .spec-text[data-spec-part]`), or its cap silently does nothing whenever the parent is a column (Grid, Vertical), on desktop and mobile alike.
- **A text child that must keep whole words in a row.** The theme breaks words anywhere by default (`word-break: break-word`), so a Fit or Fill text beside a long sibling shrinks below its longest word. Set `min-width: auto; word-break: normal; overflow-wrap: break-word` on that child, with one class more than the helper's `min-width: 0px` rules.

| Block                          | Treatment                                                                                                   |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| `snip_button_v2`               | Link type → `data-width="fit"`, otherwise from settings. Panel aliases manual for link branch.              |
| `snip_slideshow`               | Fullscreen → `fill` both axes. Normal → width from settings + `data-height="fit"` (aspect-ratio preserved). |
| `snip_heading_group`           | `custom_layout: true` → helper. `false` → manual data attribute from theme settings.                        |
| `snip_page_heading_breadcrumb` | Width setting exists → helper. Otherwise → `data-width="fit"`.                                              |
| `snip_icon_box_listing`        | Always `fill` (hardcoded).                                                                                  |
| `panel-slideshow`              | Manual aliases at bottom for all branches (fullscreen + aspect-ratio).                                      |
| `panel-custom-button`          | Manual aliases for link type's custom variable names (`--button-width` vs `--btn-size-width`).              |
