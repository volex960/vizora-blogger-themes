# Khazana / خزانة — fashion lookbook theme

A lookbook: near-white paper, wide letterspaced titles, tall 3:4 photos with no frames, and a single gold accent. Text is small and centred under each look.

![home](desktop-top.png)

## Look

- Three columns of 3:4 photos, caption under each, no card borders.
- The newest look is a full-width banner with white type on the photo.
- Category labels are letterspaced small caps in gold.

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
3. Layout: fill the header (blog title), the `التصنيفات` label widget, and the footer pages.
4. Use a portrait photo as the featured image for every look. Titles of 3-6 words read best on the banner.
5. Label handling: if at least one post carries the label `موضة`, the first page shows only those posts; if none does, every post shows. To pin another label, replace both `موضة` occurrences in Theme → Edit HTML (search for `data:post.labels any`).

## Ad slots
- `ad-top`: full-width section under the header (Layout → add an AdSense or HTML/JavaScript gadget).
- In-post slot: the dashed `مساحة إعلانية` box on the post page. Paste your ad code over that div in Theme → Edit HTML, or delete it.

## Notes
- Single XML file; every colour is a `:root` variable at the top of the stylesheet.
- Comments use Blogger's own comment system, styled to match.
- No third-party assets: the only external requests are Google Fonts.
