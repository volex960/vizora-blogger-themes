# Wajha / واجهة — portfolio theme for Blogger

> **Import status: not ready.** Blogger accepts this XML but creates no widgets for it, so the
> live blog renders empty. Nashra and Le3ba import and render correctly. This file is kept for
> reference until the rebuild lands; do not install it on a real blog yet.

A quiet, editorial portfolio: your name at the top, a statement, selected work, services, about, and one clear way to contact you. Uses Blogger posts as projects.

![Wajha home](screenshot-home-desktop.png)

## Look

- Warm off-white paper, near-black ink, one electric-blue accent. Fraunces for Latin display, Almarai + Tajawal for Arabic.
- Hero: eyebrow, large statement, lead paragraph, two calls to action, and a stats column (projects, delivery time, performance) with an availability dot.
- Scrolling marquee of skills, project grid with 4:3 covers, numbered service columns, about block with a portrait, dark contact panel.
- Subtle reveal-on-scroll for cards and sections; respects `prefers-reduced-motion`.
- Light/dark toggle and the AR/EN switch in the top bar.
- Project pages: title, client/date/type meta row, full-bleed cover, long-form body, tags, share, comments.

| Project page | Phone |
|---|---|
| ![post](screenshot-post-desktop.png) | ![mobile](screenshot-home-mobile.png) |

## Install

1. Blogger → **المظهر** → **استعادة** → **تحميل** → `wajha.xml`.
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
