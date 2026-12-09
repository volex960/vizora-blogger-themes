# PIXORA / بيكسورا — arcade & browser-games theme for Blogger

A dark arcade theme for a browser-games site: neon violet-to-cyan gradients, a big play-stage on the game page, a card grid, and a category strip. Arabic RTL first, English switch in the header.

![home](desktop-top.png)

## Look

- Near-black background (`#06070c`), one violet → blue → cyan gradient, Cairo for Arabic and Outfit for Latin.
- Home: the newest game as a wide hero card, the rest in a responsive grid, then paging.
- Game page: breadcrumbs, title, poster image, the game itself in a full-width stage, fullscreen and share buttons, tags, an ad slot, and related games from the same label.
- Category strip under the header built from your labels (labels named `أكشن`, `ألعاب`, `ألغاز`, `سباقات`, `مغامرات`, `ورق` get icons).
- Sticky header with search, mobile bottom tab bar, AR/EN switch that remembers the choice.

| Game page | Label page | Phone |
|---|---|---|
| ![game](desktop-game.png) | ![label](desktop-label.png) | ![390px](mobile-top-390.png) |

## What ships

the theme file (delivered after purchase) only. **No games are included.** The theme is the frame; each game is a normal blog post that holds its embed code. That keeps the theme free of any third-party game catalogue and keeps you clear of other people's licensing.

## Install
1. Blogger → **المظهر / Theme** → the arrow next to **تخصيص** → **استعادة / Restore** → upload the theme file (delivered after purchase).
2. Settings → Language → Arabic, so the page starts RTL.
3. Layout: fill the header (blog title), the `الأقسام` label widget, and the footer.
4. Write a game post: title, a poster image, and the game's embed code in the HTML view of the post. Label it with its category (`ألعاب`, `سباقات`, …). The home page shows every post; the label pages filter.
5. Label handling: if at least one post carries the label `ألعاب`, the first page shows only those posts; if none does, every post shows. To pin another label, replace both `ألعاب` occurrences in Theme → Edit HTML (search for `data:post.labels any`).

## Ad slots
- `ad-top`: full-width section under the header (Layout → add an AdSense or HTML/JavaScript gadget).
- In-post slot: the dashed `مساحة إعلانية` box on the game page. Paste your ad code over that div in Theme → Edit HTML, or delete it.

## Notes
- Search is Blogger's own `/search`; there is no search results page template of its own.
- Related games are pulled from the post's first label at runtime, no plugin.
- Built-in: breadcrumb markup, `BlogPosting` microdata attributes, canonical link, meta description passthrough, `prefers-reduced-motion`, lazy images. Checked at 390px wide with no horizontal scroll.
- Games that load inside an iframe need the `allowfullscreen` attribute in your embed code for the fullscreen button to work.
