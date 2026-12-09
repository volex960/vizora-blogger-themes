# Shifra / شيفرة — developer and technology blog theme

A developer blog: a numbered list of posts instead of cards, mono labels, one green accent on near-black, and code blocks styled for reading.

![home](desktop-top.png)

## Look

- Each post is a row: number, title, two-line summary, date, thumbnail.
- Code blocks are LTR on a dark surface; inline code and tables are styled.
- Section headings on posts get a # in the accent colour.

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
3. Layout: fill the header (blog title), the `المواضيع` label widget, and the footer pages.
4. Paste code inside <pre> blocks in the HTML view of a post; the theme keeps them LTR and scrollable.
5. Label handling: if at least one post carries the label `تقنية`, the first page shows only those posts; if none does, every post shows. To pin another label, replace both `تقنية` occurrences in Theme → Edit HTML (search for `data:post.labels any`).

## Ad slots
- `ad-top`: full-width section under the header (Layout → add an AdSense or HTML/JavaScript gadget).
- In-post slot: the dashed `مساحة إعلانية` box on the post page. Paste your ad code over that div in Theme → Edit HTML, or delete it.

## Notes
- Single XML file; every colour is a `:root` variable at the top of the stylesheet.
- Comments use Blogger's own comment system, styled to match.
- No third-party assets: the only external requests are Google Fonts.
