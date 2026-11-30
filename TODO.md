# TODO

## Rebuild Ichi trên Shopify Skeleton Theme (bắt đầu 2026-11-03)

> Lý do: Theme Store không nhận theme dựng từ Dawn/Horizon. Base duy nhất được chấp nhận là Skeleton.
> `main` hiện tại dựa trên Dawn nên phải rebuild.

### Trạng thái hiện tại

- **Cấu trúc nhánh (chốt 2026-11-07):**
  - `main` (`0b39289`) = Skeleton `c4b046a` + PR #2 (port Ichi, CI theme check, sửa 3 error). Mọi tính năng Ichi vào qua PR.
  - `feat/css-foundation`: **nhánh đang làm**, mở PR vào `main`. Xem mục Phase 1 bên dưới.
  - `feat/ichi-port`: đã merge (PR #2) và xoá.
  - `legacy/dawn`: `main` cũ dựa trên Dawn (tới `73f968e`). Chỉ lưu trữ.
  - `feat/gift-wrapping` (`d07ab41`, trên base Dawn): chỉ lưu trữ, **không merge**. Khi cần thì viết lại trên Skeleton, lấy logic từ đây.
  - `tom-dev/theme-settings` (PR #1): đóng, không merge, giữ để tham khảo.
- **Base đã chọn:** Skeleton v1, commit cuối `a4f32d3` (2026-02-26). Có sections, JSON templates, header/footer group và customer account menu.
  - **Không** dùng Skeleton v2 `a7a655e` (2026-10-01, block-first, không có sections/JSON template), vì chưa xác nhận Theme Store có chấp nhận hay không. Checklist chính thức vẫn yêu cầu JSON template.
- **Đã port từ `tom-dev/theme-settings`:** 7 block `blck_*`, `sections/sc_custom_section.liquid`, 26 snippet (`snip_*`, `*_styles`, `css_var_*`, `*_variables`), `.agents/skills`, cùng 288 key locale (chỉ những key code dùng tới) gộp vào `en.default.json` / `en.default.schema.json`.
- **Commit cuối trên nhánh cũ:** `1797bed` (tom-dev/theme-settings). Gồm margin của heading đặt ở lớp ngoài, step 4 cho logo, override `:empty` cho spacer/divider.
- **Git remote đã thêm:** `skeleton` (Shopify/skeleton-theme), `dawn` (Shopify/dawn).
- **Dawn để tham khảo:** `_reference/dawn/` là Dawn 16.1.1. Đã ignore trong `.gitignore`, `.shopifyignore` và `.theme-check.yml`.
  - Chỉ đọc để tham khảo hành vi, **không copy code**.
  - Tạo lại: `git archive dawn/main | tar -x -C _reference/dawn`

### Quyết định còn mở

- (không còn)

### Đã quyết

- **Gift wrapping:** không vào `main`, nằm ở `feat/gift-wrapping`, không merge.
- **Ngành cho preset đầu tiên (2026-11-08):** **gia dụng, nội thất** (home goods & furniture). Áp dụng cho demo store, art direction, ảnh/nội dung mẫu của preset.
- **CSS (2026-11-08):** **bỏ Tailwind**. Vanilla CSS hiện đại + CSS custom properties + `critical.css` (`@layer reset, base, layout`) + `{% stylesheet %}` theo block/snippet, section lớn tách `assets/sc_*.css`. **Không build, không minify** (Theme Store cấm file minified; Shopify CDN tự nén). Quy ước: `.agents/skills/shopify-theme-best-practices/references/css-standards.md`.
- **Root font-size (2026-11-08, tham khảo bear-theme `snippets/css-variables.liquid`):** 1rem = 16px ở khung 1920 (desktop) và 393 (mobile), viết `rem` = px thiết kế / 16.
  - ≥ 1920px: `100%`; 992–1919px: `clamp(75%, 100vw * 16 / 1920, 100%)` (12 → 16px); ≤ 991.98px: `clamp(87.5%, 100vw * 16 / 393, 112.5%)` (14 → 18px).
  - Min/max dùng `%` để tôn trọng cỡ chữ người dùng chỉnh (WCAG 1.4.4). Khác bear-theme: không nhảy ở 768/992, min 12px thay vì 11px.
  - Chưa làm `--100vw` khoá bằng JS khi resize như bear-theme; chỉ thêm nếu đo thấy chậm.
- **Breakpoint:** `max-width: 991.98px` (mobile/tablet) và `min-width: 992px` (desktop).
- **Biến font:** theo kiểu Skeleton `--font-<role>--<prop>` (`--font-body--family`, `--font-heading--weight`, `--font-highlight--family`…). Biến theo kiểu chữ: `--<style>-font-size/-line-height/-letter-spacing/-font-weight/-text-transform` (`display`, `h1`–`h6`, `subheading`, `paragraph`, `description`, `label`).
- **Màu:** biến màu là màu đầy đủ; độ trong suốt dùng `color-mix(in srgb, var(--color-foreground) 15%, transparent)`. Màu nhấn dùng `--color-accent` (tạm fallback về `--color-foreground` đến khi có color scheme).

### Phase 1: Nền tảng

`shopify theme check`: **0 error**, CI chạy theme check trên mọi PR. Dawn còn sót: 3 error đã sửa trong PR #2.

#### `feat/css-foundation` (tạo từ `main` 2026-11-07, đổi tên từ `feat/tailwind-setup` 2026-11-08)

> Xong, PR #3 (Theme Check pass), chờ merge.

- [x] Skill `shopify-theme-best-practices`: bỏ Tailwind, thêm `references/css-standards.md`, Dawn → Skeleton, header snippet `{% doc %}`, CORE thành tùy chọn. Skill `lighthouse-theme-lab`, `perf-quality`: bỏ bước build/minify.
- [x] `package.json` (không dependency): `npm run dev` (= `shopify theme dev --store ichi-eqdepwbe`), `npm run check`, `npm run package`.
- [x] Root font-size co giãn trong `critical.css`.
- [x] Quy đổi `rem`: Liquid `divided_by: 10.0` → `16.0` (35 chỗ), rem viết cứng chia 1.6, viền mảnh dùng `px`.
- [x] Breakpoint: 12 media query + `sizes` của logo `750px` → `992px`.
- [x] Màu kiểu Dawn: 16 chỗ `rgb(a)(var(--color-…))` → `var()` / `color-mix()`; `--color-base-accent-1` → `--color-accent`.
- [x] Biến font: `--font-body-family`… → `--font-body--family`…; bỏ `--font-*-scale` cũ của Dawn.
- [x] `critical.css`: `@layer reset, base, layout`; base typography (body, `h1`–`h6`, `.h0`–`.h6`, `.subheading`, có fallback đến khi có settings), `.page-width`, `.visually-hidden` (unlayered), `:focus-visible`, `prefers-reduced-motion`. **Không** thêm `div:empty { display: none }`.
- [ ] Chạy `npm run dev` xem block ở 1920 / 1366 / 991 / 393 (chưa kiểm tra giao diện).
- [x] PR #3 đã merge vào `main` (fast-forward, 2026-11-08).

#### `feat/settings-schema` (tạo từ `feat/css-foundation` 2026-11-08; PR #3 đã merge nên giờ nằm ngay trên `main`)

> **Điểm dừng (2026-11-08):** đã viết settings theo bộ "New" trong Figma (`35033:107180`), nối vào CSS variables, đã push và mở **PR #4**. Chưa xem giao diện bằng `npm run dev`.

Đã làm (126 setting, 8 nhóm, theme check 0 error):
- [x] **Logo and favicon:** `logo`, `logo_inverse`, `favicon` (favicon đã gắn vào `theme.liquid`).
- [x] **Layout:** `main_corner` (30/20/10/0, thang radius theo bảng Figma → `--radius-main/-small/-x-small/-2x-small`), `page_width` (1200–1920, mặc định 1440), `min_page_margin`.
- [x] **Animations:** chỉ có `reduce_motion` (đã có CSS).
- [x] **Typography:** font heading/highlight/body (Inter); Paragraph (size 14/16/18 + mobile, line height, letter spacing, paragraph spacing, weight); Highlight; Display, H1–H6 (size + mobile size theo range Figma, line height 100–160%, letter spacing −20→20%, weight, case); Subheadings (font heading/body); Label (12/14/16). Description tự suy ra từ Paragraph (−2px).
- [x] **Colors:** `color_schemes` (18 màu theo Figma + `background_gradient` bắt buộc cho role background), 4 scheme mặc định trong `settings_data.json`, `default_color_scheme`. CSS: scheme mặc định ở `:root`, class `color-scheme-N` đổi scheme. Custom section chuyển sang setting `color_scheme`.
- [x] **Section:** Classic/Bento, spacing, gutter, corner radius (Main/Small/Extra small/None/Custom, chỉ Bento), padding desktop + mobile (mobile mặc định 16).
- [x] **Button and input:** height desktop/mobile, shape + corner radius (dùng chung cho input, social), hover effect, button link style, advanced (weight, letter spacing, case), input style/box style/show labels.
- [x] **Social media:** type, style, box style, shape (Icon: square/rounded/circle; Text: square/rounded/pill), corner radius, size + mobile, 9 tài khoản, 7 tuỳ chọn chia sẻ.

Đã chốt (2026-11-08): giữ settings mới như đã viết, **không** khôi phục giá trị từ `tom-dev/theme-settings`; container width mặc định **1440**, font mặc định **Inter**.

Còn lại:
- [ ] Chạy `npm run dev` kiểm tra giao diện + theme editor (visible_if, color scheme, font).
- [x] `theme_info`: `theme_name` Ichi, `theme_author` **Tom** (theo cấu trúc bear-theme).
- [ ] `theme_documentation_url`, `theme_support_url`: vẫn là link của Shopify, cập nhật khi có trang tài liệu/hỗ trợ (bắt buộc trước khi nộp Theme Store).
- [ ] Setting đã có nhưng **chưa có CSS/JS dùng tới** (làm cùng block/component tương ứng ở Phase 2): button height, hover effect, link style, input style/box style/show labels, social text/boxed hiển thị đầy đủ.
- [ ] Animations còn lại trong Figma (custom cursor, smooth scroll, page transition, bottom blur overlay, animation on scroll, parallax strength): thêm khi làm tính năng, không thêm setting rỗng.
- [x] Page background = lớp nền của toàn website: setting `page_color_background` (color_background, mặc định `#F5F5F5`, theo bear-theme) → `--color-page-background` trên `body`; mỗi section tô nền theo color scheme của nó.
- [x] Khung mobile Figma là **393px** (đã xác nhận 2026-11-08).

#### Việc khác trong Phase 1
- [ ] Tham khảo **Arctos theme** về cách dựng layout HTML và setting padding, margin (ưu tiên thuộc tính logic `block_start`/`block_end`/`inline_start`/`inline_end` hỗ trợ RTL).
- [ ] Snippet chưa có file nào gọi: `snip_share_links` (gọi khi làm block share ở Phase 2). `snip_icon`, `snip_icon_path`, `*_variables` đã được dùng.
- [ ] `snip_icon_path`: Liquid complexity 139 > 120. Tách thành nhiều snippet hoặc dùng file SVG.
- [ ] Viết lại `README.md` cho Ichi (hiện vẫn là README của Skeleton).
- [ ] Xoá `node_modules/` cũ ở máy (Tailwind 3.4.19 từ nhánh Dawn, không còn dùng).


### Đổi `main` sang Skeleton sạch

- [x] Push `legacy/dawn`, `feat/gift-wrapping`, `feat/ichi-port` lên origin
- [x] Reset `main` về `c4b046a` và force-push
- [x] Mở PR `feat/ichi-port` → `main` (#2), đã merge fast-forward (2026-11-07)
- [x] Đóng PR #1 (không merge)
- [x] Xóa nhánh `rebuild/skeleton`, `feat/ichi-port` (sau khi merge)
- [x] Đổi email commit toàn bộ lịch sử sang `tancaodev.github@gmail.com` và force-push (2026-11-07). Repo có `user.email` local.

### Lộ trình các phase (ước lượng, 1 dev)

1. Nền tảng: settings_schema, layout, CSS vars, helper, image snippet, section group (≈ 1–1.5 tuần)
2. Hệ thống block: port xong cộng `blck_group` (2 lớp: margin và width ở lớp ngoài cùng `shopify_attributes`), text, button, image, custom liquid, menu, social, newsletter, payment icons (≈ 1–1.5 tuần)
3. Header & footer: menu nhiều cấp, bộ chọn country/language, predictive search, Follow on Shop (≈ 1 tuần)
4. Product: block riêng cho price, variant, buy buttons, pickup, installments, `@app`; media 3D/video; related + complementary; selling plans (≈ 2 tuần)
5. Collection & search: facets, sort, pagination, unit price (≈ 1.5 tuần)
6. Cart: page + drawer, discounts, selling plans, accelerated checkout (≈ 1 tuần)
7. Template còn lại: blog, article, page, contact, 404, password, gift card, customer accounts (≈ 1 tuần)
8. Section cho homepage (≈ 1.5–2 tuần)
9. Locale (≈ 3–4 ngày)
10. QA: theme check 0 error, Lighthouse a11y ≥ 90 trên home/product/collection (desktop + mobile), test trình duyệt, audit `theme-store-requirements` (≈ 1.5–2 tuần)

