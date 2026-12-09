# Mal3ab / ملعب — sports news and results theme

A sports desk: navy background, electric lime accent, a lime edge on every result row, uppercase headlines and Archivo numbers for dates.

![home](desktop-top.png)

## Look

- Results and match reports are rows with a 5px lime edge and a 16:9 photo.
- The lead story is a full-width banner with a lime underline.
- Headlines and section titles are uppercase for a scoreboard feel.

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
3. Layout: fill the header (blog title), the `الرياضات` label widget, and the footer pages.
4. Use short, uppercase-friendly headlines. A match report works well as a post with a table of the result.
5. Label handling: if at least one post carries the label `رياضة`, the first page shows only those posts; if none does, every post shows. To pin another label, replace both `رياضة` occurrences in Theme → Edit HTML (search for `data:post.labels any`).

## Ad slots
- `ad-top`: full-width section under the header (Layout → add an AdSense or HTML/JavaScript gadget).
- In-post slot: the dashed `مساحة إعلانية` box on the post page. Paste your ad code over that div in Theme → Edit HTML, or delete it.

## Notes
- Single XML file; every colour is a `:root` variable at the top of the stylesheet.
- Comments use Blogger's own comment system, styled to match.
- No third-party assets: the only external requests are Google Fonts.
