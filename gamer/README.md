# Gamer / غيمر — game review theme

An esports review theme in light mode, deliberately different from a dark arcade skin: white cards, sharp 16:9 art, an orange accent, uppercase Archivo meta and a star rating chip.

![home](desktop-top.png)

## Look

- Three columns of 16:9 art with an uppercase category chip.
- The newest review is a 21:9 banner.
- Post headings get an orange edge; the label chip is tinted orange.

- Arabic RTL first, English switch in the header (remembered per visitor).
- Sticky header with search, label strip under it, mobile bottom bar.
- Post pages: breadcrumbs, meta line, featured image, share buttons (WhatsApp / X / Facebook / copy), tags, an ad slot, related posts from the same label, comments.
- SEO: canonical link, meta description passthrough, `BlogPosting` and `BreadcrumbList` structured data, semantic headings.
- No framework, no jQuery. Checked at 390px with no horizontal scroll.

| Home (desktop) | Phone (390px) |
|---|---|
| ![desktop](desktop-top.png) | ![mobile](mobile-top-390.png) |

## Install
1. Blogger → **المظهر / Theme** → the arrow next to **تخصيص** → **استعادة / Restore** → upload the theme file (delivered after purchase).
2. Settings → Language → Arabic, so the page starts RTL.
3. Layout: fill the header (blog title), the `الأقسام` label widget, and the footer pages.
4. Use a 16:9 screenshot or key art as the featured image; the grid crops to that ratio.
5. Label handling: if at least one post carries the label `ألعاب`, the first page shows only those posts; if none does, every post shows. To pin another label, replace both `ألعاب` occurrences in Theme → Edit HTML (search for `data:post.labels any`).

## Ad slots
- `ad-top`: full-width section under the header (Layout → add an AdSense or HTML/JavaScript gadget).
- In-post slot: the dashed `مساحة إعلانية` box on the post page. Paste your ad code over that div in Theme → Edit HTML, or delete it.

## Notes
- Single XML file; every colour is a `:root` variable at the top of the stylesheet.
- Comments use Blogger's own comment system, styled to match.
- No third-party assets: the only external requests are Google Fonts.
