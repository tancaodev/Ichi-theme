# Viewport-relative Full settings and legacy Fill exceptions

## Why this reference exists

The theme's normal sizing vocabulary is:

- **Fit**: size to content.
- **Fill**: consume `100%` of the parent or the remaining space on the active flex axis.
- **Custom %**: resolve against the containing block.
- **Custom px**: use a fixed length.

The normal implementation reflects that contract: `--size-fill` is `100%`, `master-css-height` maps a height value of `fill` to it, and `master-css-direction` gives a `data-height="fill"` child flexible space in a column container.

Viewport-budget height choices use **Full** to mean approximately:

```css
100dvh - visible header - visible topbar - section/page gaps - sticky/section offsets
```

The canonical budget is published by `snippets/panel-sticky-viewport-height.liquid` as `--sticky-viewport-height`, with `--sticky-viewport-standalone-max-height` and `--sticky-viewport-static-fill-height` for standalone and coordinated static states. Header and topbar JavaScript update the runtime inputs as chrome appears, hides, or leaves normal flow.

**Full** is reserved for this viewport-budget contract. **Fill** remains parent-relative. Sticky Content, Shop the Look: Split, and Article V2 normalize legacy saved `fill` values so existing theme data keeps the same layout after the terminology migration.

## Complete merchant-facing Full inventory

| Surface                              | Setting/value                              | Breakpoint | Actual contract                                                                                                                                          | Schema                                            | Runtime implementation                                                                                                                    |
| ------------------------------------ | ------------------------------------------ | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Sticky Content → Sticky column       | `grp_height: full`                         | Desktop    | At least 100% of the available sticky viewport budget; intrinsic content may make it taller.                                                             | `blocks/_blck_sticky_content_sticky.liquid`       | `snippets/snip_sticky_content_block.liquid`                                                                                               |
| Sticky Content → Sticky column       | `grp_height_on_mb: full`                   | Mobile     | At least the static available viewport budget for the section index; header hide/reveal does not change it.                                              | `blocks/_blck_sticky_content_sticky.liquid`       | `snippets/snip_sticky_content_block.liquid`                                                                                               |
| Sticky Content → Sticky column       | `grp_height_on_mb: custom`, unit `percent` | Mobile     | The selected percentage multiplies that static section-index budget. For example, 60% means 60% of the available mobile viewport, not 60% of the parent. | `blocks/_blck_sticky_content_sticky.liquid`       | `snippets/snip_sticky_content_block.liquid`                                                                                               |
| Sticky Content → Main column         | `grp_height: full`                         | Desktop    | At least 100% of the available sticky viewport budget; mobile remains Fit.                                                                               | `blocks/_blck_sticky_content_main.liquid`         | `snippets/snip_sticky_content_block.liquid`                                                                                               |
| Shop the Look: Split → Content group | `grp_height: full`                         | Desktop    | At least 100% of the available sticky viewport budget; mobile inherits this value unless its size override is enabled.                                   | `blocks/_blck_shop_the_look_content_group.liquid` | `snippets/snip_shop_the_look_content_group.liquid`, `snippets/panel-shop-the-look-content-group.liquid`                                   |
| Shop the Look: Split → Content group | `grp_height_on_mb: full`                   | Mobile     | At least the static available viewport budget for the section index; header hide/reveal does not change it.                                              | `blocks/_blck_shop_the_look_content_group.liquid` | `snippets/snip_shop_the_look_content_group.liquid`, `snippets/panel-shop-the-look-content-group.liquid`                                   |
| Featured Product → Product details   | `pid_height: full`                         | Desktop    | At least 100% of the available sticky viewport budget for Classic details; mobile remains Fit.                                                           | `blocks/_blck_featured_product_details.liquid`    | `snippets/snip_product_information_details.liquid`, `snippets/panel-product-information-details.liquid`                                   |
| Main Product → Product details       | `pid_height: full`                         | Desktop    | At least 100% of the available sticky viewport budget for Classic details; mobile remains Fit.                                                           | `blocks/_blck_product_information_details.liquid` | `snippets/snip_product_information_details.liquid`, `snippets/panel-product-information-details.liquid`                                   |
| Article V2 → Side featured image     | `featured_image_height: full`              | Desktop    | Fills the available sticky viewport budget while the media surface remains sticky.                                                                       | `blocks/_blck_article_featured_image.liquid`      | `snippets/snip_article_detail_sc_v2.liquid`, `snippets/panel-article-detail-sc-v2.liquid`, `snippets/panel-article-featured-image.liquid` |
| Article V2 → Side featured image     | `featured_image_height_on_mb: full`        | Mobile     | Fills the available post-header/topbar viewport budget after the side layout collapses into the mobile stack.                                            | `blocks/_blck_article_featured_image.liquid`      | `snippets/panel-article-featured-image.liquid`                                                                                            |
| Look stage → Stage                   | `stage_height: full`                       | Both       | The static available viewport budget for the section index (`--sticky-viewport-static-fill-height`); the stage is not sticky.                            | `blocks/blck_look_stage.liquid`                   | `snippets/snip_look_stage.liquid`, `snippets/styles-look-stage.liquid`                                                                    |

No merchant-facing height value named **Fill** maps to the shared available-viewport budget. Width values named Fill, ordinary group/block height values handled only by `master-css-height`, and flex `data-height="fill"` values remain parent/flex-relative.

## Coordinated behavior within viewport Full settings

### Sticky Content equal-Full state

When both Sticky and Main columns use Full and their intrinsic content fits, the component can replace independently changing sticky heights with one shared static height. The height is still viewport-derived, not parent-relative.

- `snippets/snip_sticky_content.liquid` owns the static-fill container and probe.
- `snippets/panel-sticky-content.liquid` sizes the probe.
- `snippets/snip_sticky_content_block.liquid` consumes the dynamic or static height.
- `frontend/entrypoints/components/sticky-content-block.js` accepts or rejects the equal-Full state.

### Product equal-height and standalone states

Product media uses available-viewport height automatically for carousel or single-media layouts. This is related infrastructure, not a merchant-facing height choice named Fill. Featured Product and Main Product details expose this behavior explicitly as `pid_height: full` when the product information style is Classic. Bento always resolves to Fit, including when legacy theme data retains a hidden `pid_height: full` value.

- `snippets/snip_product_information_media.liquid` marks the media as `full-height` and a sticky viewport consumer.
- `snippets/panel-product-information-media.liquid` clamps the viewport-derived media height between `43.75rem` and `87.5rem`.
- `snippets/snip_ctn_featured_product.liquid` coordinates static equal-height media and Full product details.
- `snippets/snip_ctn_main_product.liquid` coordinates static product-media height with Fit or Full main-product details.
- `frontend/entrypoints/components/product-sticky-layout.js` accepts or rejects the shared static state.
- `frontend/entrypoints/components/product-media-gallery.js` manages standalone full-height locking.

## Other viewport consumers that are not Full height choices

These use the same budget infrastructure but expose no merchant-facing height option named Fill:

- `snippets/snip_featured_collection_heading.liquid` and `snippets/panel-featured-collection-heading.liquid` cap and position the sticky heading within the available viewport.
- `snippets/snip_featured_products_slideshow_products.liquid` sizes the Featured Products Slideshow stage from the dynamic viewport budget while its repeated scroll-distance steps reserve the larger of the static and standalone budgets to isolate downstream document flow without clamping first-section growth.
- Section height value `full`, slideshow **Full size**, and popup/drawer **Fullscreen** settings use separate full-screen contracts. Do not unify them with the available-viewport height choices unless their behavior is intentionally being changed.

## Shared infrastructure

- `snippets/body_styles.liquid` loads the global sticky viewport panel.
- `snippets/panel-sticky-viewport-height.liquid` defines the dynamic, standalone, and static viewport budgets.
- `frontend/entrypoints/components/header-v3.js` publishes header-aware runtime top and height inputs.
- `frontend/entrypoints/components/topbar.js` publishes topbar-aware runtime inputs and responds to topbar layout changes.
- `snippets/css-variables.liquid` defines `--100dvh`, the header/topbar fallbacks, and the normal `--size-fill: 100%` baseline that makes the terminology difference explicit.

## Completed Fill → Full migration boundary

Do not globally replace `fill` with `full`. Most Fill values correctly mean parent/flex fill.

The viewport-specific migration uses these rules:

1. The visible option and stored enum are **Full** / `full` on only the inventoried surfaces.
2. Sticky Content, Shop the Look: Split, and Article V2 normalize legacy saved `fill` values to `full` before component data attributes and runtime selectors are emitted.
3. Presets, templates, and defaults for the inventoried setting IDs use `full`.
4. Sticky Content custom mobile percentages remain tied to the viewport budget even though they are not labeled Full.
5. Internal shared names such as `data-sticky-static-fill`, `--sticky-viewport-static-fill-height`, and product fill-pair markers remain implementation terminology; they are not merchant-facing height values or sizing enums.
