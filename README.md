# VIZORA Blogger themes

Original Blogger themes built from scratch for Arabic-first sites: magazine/news, arcade games, portfolio, product landing, and an arcade theme for a browser-games site. Every theme ships as a single XML file you import into Blogger. The XML files are delivered after purchase (see the store link above), not stored in this repo. No build step, no framework, no jQuery.

Store (prices in EGP): https://volex960.github.io/vizora-blogger-themes/

Built by [VIZORA Creative Media](https://vizora.surge.sh/) · [@ahmed_vizora](https://x.com/ahmed_vizora)

| Theme | Use it for | Preview |
|---|---|---|
| **[Nashra / نشرة](nashra/)** | Magazine, news site, editorial blog | [demo](nashra/preview-home.html) |
| **[Le3ba / لعبة](le3ba/)** | Arcade, browser games, game reviews | [demo](le3ba/preview-home.html) |
| **[Wajha / واجهة](wajha/)** | Portfolio, studio, personal services | [demo](wajha/preview-home.html) |
| **[Barq / برق](barq/)** | Product landing page, digital product sales | [screens](barq/desktop-top.png) |
| **[PIXORA / بيكسورا](pixora/)** | Browser-games site, arcade, game reviews | [screens](pixora/desktop-top.png) |
| **[Sahifa / صحيفة](sahifa/)** | Newspaper front page, daily news | [screens](sahifa/desktop-top.png) |
| **[Shifra / شيفرة](shifra/)** | Developer blog, tutorials, tech articles | [screens](shifra/desktop-top.png) |
| **[Matbakh / مطبخ](matbakh/)** | Recipes and food blog | [screens](matbakh/desktop-top.png) |
| **[Rehla / رحلة](rehla/)** | Travel, destinations, photo stories | [screens](rehla/desktop-top.png) |
| **[Khazana / خزانة](khazana/)** | Fashion, style lookbook | [screens](khazana/desktop-top.png) |
| **[Mal3ab / ملعب](mal3ab/)** | Sports news, results, match reports | [screens](mal3ab/desktop-top.png) |
| **[Marah / مرح](marah/)** | Kids, family, parenting blog | [screens](marah/desktop-top.png) |
| **[Gamer / غيمر](gamer/)** | Game reviews and esports | [screens](gamer/desktop-top.png) |
| **[Yawmiyat / يوميات](yawmiyat/)** | Personal journal, notes, diary | [screens](yawmiyat/desktop-top.png) |
| **[Souq / سوق](souq/)** | Product catalogue, shop, affiliate | [screens](souq/desktop-top.png) |

## What every theme has

- **Arabic RTL first.** Layout, type and spacing are built for Arabic. A one-tap switch turns the interface English (LTR) and remembers the choice.
- **Real Blogger XML.** Layouts v3, custom `Blog` widget templates, editable sections and widgets. Imports into Blogger's theme editor with no errors.
- **Fast on a phone.** No framework, no jQuery, system-safe fonts plus two Google Fonts families, lazy-loaded images, CSS-only where CSS is enough. Layout checked at 390px.
- **Finished details.** Sticky navigation, mobile drawer, search, thumbnails on list pages, share buttons, styled comments, 404 handling, `prefers-reduced-motion` support.
- **SEO basics.** Canonical link, meta description passthrough, `all-head-content`, semantic headings, article schema attributes on posts.

## Install (2 minutes)

1. In Blogger, open **المظهر / Theme** → the arrow next to **تخصيص** → **استعادة / Backup**.
2. Click **تحميل / Upload**, pick the theme's XML file (delivered after purchase), confirm.
3. Open **التنسيق / Layout** and fill the widgets: header title, pages menu, sidebar (popular posts, labels), footer links.
4. Set the blog language to Arabic in **الإعدادات / Settings → اللغة** so `dir="rtl"` is correct on first load.

The AR/EN switch and the dark-mode switch (Nashra, Wajha) are in the top bar; both remember the visitor's choice in `localStorage`.

## Repo layout

```
nashra/   (XML delivered after purchase)  + README, previews, screenshots
le3ba/    le3ba.xml   + README, previews, screenshots
wajha/    wajha.xml   + README, previews, screenshots
barq/     barq.xml    + README, screenshots
pixora/   pixora.xml  + README, screenshots
sahifa/ shifra/ matbakh/ rehla/ khazana/ mal3ab/ marah/ gamer/ yawmiyat/ souq/
          one folder per niche theme: XML + README + screenshots
```

Each folder has `preview-home.html` and `preview-post.html`: static renders of the theme with sample content, so you can look at the design without touching a blog.

## Licence

Free to use and modify on your own sites and your clients' sites. Do not resell or redistribute the theme files as your own template. See [LICENSE](LICENSE).

## Roadmap

Blog (long-form reading), news (dense front page), and a second arcade layout with a game detail page template. Issues and requests welcome.
