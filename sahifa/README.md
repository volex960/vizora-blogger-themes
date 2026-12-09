# Sahifa / صحيفة — newspaper theme for news sites

A newspaper front page, not a card grid: hairline rules, a heavy top rule over each story, a full-width lead story and Naskh headlines that read like print. The body is set in Naskh at 19px for long Arabic reading.

![home](desktop-top.png)

## Look

- Lead story: the newest post, full width, 21:9 photo.
- The rest sit in three columns under a rule, kicker above the headline.
- Category chips are flat underlines, not pills, to keep the print feel.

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
4. Long headlines are fine: the lead story clamps to three lines and the columns to two.
5. Label handling: if at least one post carries the label `أخبار`, the first page shows only those posts; if none does, every post shows. To pin another label, replace both `أخبار` occurrences in Theme → Edit HTML (search for `data:post.labels any`).

## Ad slots
- `ad-top`: full-width section under the header (Layout → add an AdSense or HTML/JavaScript gadget).
- In-post slot: the dashed `مساحة إعلانية` box on the post page. Paste your ad code over that div in Theme → Edit HTML, or delete it.

## Notes
- Single XML file; every colour is a `:root` variable at the top of the stylesheet.
- Comments use Blogger's own comment system, styled to match.
- No third-party assets: the only external requests are Google Fonts.
