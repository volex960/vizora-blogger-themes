# Nashra / نشرة — magazine & news theme for Blogger

A light, editorial theme for a news site or a magazine blog. Big featured story on top, a three-card news grid, a proper sidebar, and an article layout that is comfortable to read in Arabic for a long time.

![Nashra home](screenshot-home-desktop.png)

## Look

- Paper-white background, ink-black type, one crimson accent and a gold hairline. Playfair Display for Latin, Almarai for headings, Tajawal for body.
- Hero block: one lead story with a full-bleed photo and a gradient scrim, two secondary stories stacked beside it.
- Cards with a category kicker, two-line summary and author/date line.
- Sticky category bar, search overlay, mobile drawer.
- **Dark mode** toggle in the top bar (saved per visitor).
- Article pages: reading-progress bar, lead paragraph, drop-of-type headings, blockquote style, pull tags, author box, styled comments, share to WhatsApp / X / Facebook / copy link.

| End of page | Phone |
|---|---|
| ![end of page](screenshot-cta-desktop.png) | ![mobile](screenshot-home-mobile.png) |

## Install

1. Blogger → **المظهر** → arrow next to **تخصيص** → **استعادة** → **تحميل** → the theme file (delivered after purchase).
2. **التنسيق** → add your pages to the menu widget, and put **المشاركات الشائعة (Popular posts)** and **التسميات (Labels)** in the sidebar.
3. Settings → Language → Arabic.

## What to edit

| What | Where |
|---|---|
| Site name, tagline, logo | Header widget (Layout), or replace the `.brand-mark` letter in the theme HTML |
| Accent colour, paper, ink | `:root` variables at the top of the `<b:skin>` CSS block |
| Nav "مباشر / Live" label | `.nav-live` block in the theme HTML |
| Newsletter box | the `.newsletter` block in the sidebar markup |
| Footer columns | footer markup near the end of the theme HTML |

Section headings and UI strings carry `data-ar` / `data-en` attributes; edit both to change the wording in each language.

## Notes

- The featured image on cards and the hero uses Blogger's post image (`data:post.featuredImage`), so set an image in each post.
- The first three posts on the front page are used by the hero; the grid starts from the fourth.
- The theme uses Blogger's built-in comment system, so comments keep working with no extra setup.

Free for your own sites and client work. Please don't resell the file as a template.

## Home page category (label)

The home page shows only posts carrying the label **أخبار** (news). Label pages and search results are never filtered. If no post has that label yet, the home page falls back to showing all posts, so a new blog is never empty. To change the category, edit the label name in the `any (l => l.name == "أخبار")` condition in the theme file (delivered after purchase).

## Preview (live Blogger render)
Captured from this theme imported into a real Blogger blog: `screenshot-home-desktop.png`, `screenshot-cta-desktop.png` (end-of-page call to action) `screenshot-home-mobile.png` (390px) and `screenshot-cta-mobile.png`.

> The "Powered by Blogger" attribution block is hidden with CSS (`.attribution`). Remove that rule if you want it back.
