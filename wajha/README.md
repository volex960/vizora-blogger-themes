# Wajha / واجهة — portfolio theme for Blogger


A light, editorial portfolio: your name at the top, a statement, selected work, and one clear way to contact you. Uses Blogger posts as projects. Verified live on Blogger: the theme imports and renders, posts appear as project cards, and the AR/EN switch works.

![Wajha home](screenshot-home-desktop.png)

## Look

- Warm off-white paper (#f6f5f1), near-black ink, one electric-blue accent (#2f5bff). Almarai + Tajawal for Arabic, Fraunces for Latin display.
- Hero: eyebrow, large statement, lead paragraph, two calls to action, and a stats column (projects, delivery time, performance) with an availability dot.
- Scrolling marquee of skills, project grid with 4:3 covers, numbered service columns, about block with a portrait, dark contact panel.
- Subtle reveal-on-scroll for cards and sections; respects `prefers-reduced-motion`.
- Light/dark toggle and the AR/EN switch in the top bar.
- Project pages: title, client/date/type meta row, full-bleed cover, long-form body, tags, share, comments.

| End of page | Phone |
|---|---|
| ![end of page](screenshot-cta-desktop.png) | ![mobile](screenshot-home-mobile.png) |

## Install

1. Blogger → **المظهر** → **استعادة** → **تحميل** → the theme file (delivered after purchase).
2. **التنسيق** → set the header title to your name, add pages (Work, About, Contact) to the menu widget, and put your email/WhatsApp in the footer HTML widget.
3. Create a page called `contact` if you want the "كلّمني" button to land on it (the button points at `/p/contact.html`).
4. Settings → Language → Arabic.

## What to edit

| What | Where |
|---|---|
| Hero statement and lead paragraph | `.hero-title` and `.lead` spans (both carry `data-ar` / `data-en`) |
| Stats numbers | `.hero-meta .stat` block |
| Services (three columns) | `.services` block |
| About text and portrait | `.about` block, replace the image `src` |
| Contact panel wording | `.contact` block |
| Accent colour | `--accent` in `:root` |

Posts are your projects: the first post image becomes the card cover, the post labels become the tags, and the post author is shown as the client on the project page.

Free for your own sites and client work. Please don't resell the file as a template.

## Home page category (label)

The home page shows only posts carrying the label **مشاريع** (projects). Label pages and search results are never filtered. If no post has that label yet, the home page falls back to showing all posts, so a new blog is never empty. To change the category, edit the label name in the `any (l => l.name == "مشاريع")` condition in the theme file (delivered after purchase).

## Preview (live Blogger render)
Captured from this theme imported into a real Blogger blog: `screenshot-home-desktop.png`, `screenshot-cta-desktop.png` (end-of-page call to action) `screenshot-home-mobile.png` (390px) and `screenshot-cta-mobile.png`.

> The "Powered by Blogger" attribution block is hidden with CSS (`.attribution`). Remove that rule if you want it back.
