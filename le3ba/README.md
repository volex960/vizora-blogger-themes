# Le3ba / لعبة — arcade & games theme for Blogger

A dark, neon theme for a browser-games portal or a gaming blog. Built so a game can be played inside the post itself.

![Le3ba home](screenshot-home-desktop.png)

## Look

- Near-black background with a cyan-to-violet gradient, Rajdhani for numbers and labels, Cairo for Arabic headings.
- Featured "game of the week" hero with a play button, two spotlight tiles beside it.
- Game grid with hover zoom and a play overlay; category chips that scroll on a phone.
- Inline search in the header, mobile drawer, back-to-top.
- Game pages: title, "play free, no download" line, then the post body where the embed sits. `iframe` inside a post is styled as a 16:9 frame with a neon edge, so an embedded game looks like part of the page.
- Sidebar: call-to-action box, most played, categories.

| End of page | Phone |
|---|---|
| ![end of page](screenshot-cta-desktop.png) | ![mobile](screenshot-home-mobile.png) |

## Install

1. Blogger → **المظهر** → **استعادة** → **تحميل** → the theme file (delivered after purchase).
2. **التنسيق** → add categories to the menu widget (they render as chips), and **المشاركات الشائعة** + **التسميات** in the sidebar.
3. Settings → Language → Arabic.

## Posting a game

Write a post, set a featured image (the game's cover), put the game's `<iframe>` at the top of the body, then a short "how to play" list. The first three posts on the front page feed the hero and the two tiles.

## What to edit

| What | Where |
|---|---|
| Accent gradient | `--cyan` and `--violet` in `:root` |
| Hero badge text ("لعبة الأسبوع") | the `tag--hot` span in the hero includable |
| Star rating / "مجاني" chips | `.game .meta` block |
| Sidebar CTA | `.cta-box` block |

Free for your own sites and client work. Please don't resell the file as a template.

## Home page category (label)

The home page shows only posts carrying the label **ألعاب** (games). Label pages and search results are never filtered. If no post has that label yet, the home page falls back to showing all posts, so a new blog is never empty. To change the category, edit the label name in the `any (l => l.name == "ألعاب")` condition in the theme file (delivered after purchase).

## Preview (live Blogger render)
Captured from this theme imported into a real Blogger blog: `screenshot-home-desktop.png`, `screenshot-cta-desktop.png` (end-of-page call to action) `screenshot-home-mobile.png` (390px) and `screenshot-cta-mobile.png`.

> The "Powered by Blogger" attribution block is hidden with CSS (`.attribution`). Remove that rule if you want it back.
