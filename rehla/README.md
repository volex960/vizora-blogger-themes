# Rehla / رحلة — travel and destinations theme

A travel theme built around photos: tall image cards with a gradient scrim, the title and summary sitting on the photo, one gold accent on deep teal.

![home](desktop-top.png)

## Look

- Three columns of 3:4 photo cards; the newest destination is a 21:9 banner.
- Text sits on the image, so a post's featured image is the design.
- Post pages keep the same teal and gold palette with underlined section headings.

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
3. Layout: fill the header (blog title), the `الوجهات` label widget, and the footer pages.
4. Give every post a strong landscape photo as its featured image. The title sits on the photo, so short titles read best.
5. Label handling: if at least one post carries the label `سفر`, the first page shows only those posts; if none does, every post shows. To pin another label, replace both `سفر` occurrences in Theme → Edit HTML (search for `data:post.labels any`).

## Ad slots
- `ad-top`: full-width section under the header (Layout → add an AdSense or HTML/JavaScript gadget).
- In-post slot: the dashed `مساحة إعلانية` box on the post page. Paste your ad code over that div in Theme → Edit HTML, or delete it.

## Notes
- Single XML file; every colour is a `:root` variable at the top of the stylesheet.
- Comments use Blogger's own comment system, styled to match.
- No third-party assets: the only external requests are Google Fonts.
