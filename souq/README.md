# Souq / سوق — product catalogue and shop theme

A product catalogue: white background, four columns, square product shots on light grey, a teal buy button, and category chips that work as filters.

![home](desktop-top.png)

## Look

- Four-column catalogue of square images with a buy button on every card.
- The newest product is a wide split banner: image on one side, copy on the other.
- Post pages suit spec tables, which are styled with a light header row.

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
4. Each product is a post: photo first, a short description, then a spec table if you need one. Link the buy button in the post body to your store or affiliate URL.
5. Label handling: if at least one post carries the label `متاجر`, the first page shows only those posts; if none does, every post shows. To pin another label, replace both `متاجر` occurrences in Theme → Edit HTML (search for `data:post.labels any`).

## Ad slots
- `ad-top`: full-width section under the header (Layout → add an AdSense or HTML/JavaScript gadget).
- In-post slot: the dashed `مساحة إعلانية` box on the post page. Paste your ad code over that div in Theme → Edit HTML, or delete it.

## Notes
- Single XML file; every colour is a `:root` variable at the top of the stylesheet.
- Comments use Blogger's own comment system, styled to match.
- No third-party assets: the only external requests are Google Fonts.
