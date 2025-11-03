# Quick guide

In order to create a new piece of news to be displayed on the home page, you need to create a Markdown (or MDX) file in this location: `/src/content/news/NewPieceOfNews.md`

> **NOTE (MDX):** The MDX (.mdx) format offers much wider possibilities, such as embedding Astro components, but for the sake of simplicity, we will focus on the Markdown format in this guide. The MDX format is described in the [MDX documentation](https://mdxjs.com/docs/).

The Markdown file has the following fields in the header available:

| FIELD | DESCRIPTION | EXAMPLE |
| :--- | :--- | :--- |
| ***title*** | *mandatory, string* | `"Awards for posters"` |
| ***date*** | *mandatory, string in the format YYYY-MM-DD* | `"2026-03-31"` |
| *updatedDate* | *optional, string int he format YYYY-MM-DD* | `"2026-04-01"` |
| *image* | *optional, string:* name of the file within `/src/assets/images` | `"group-photo.jpg"` |
| *useImageInHeader* | *optional (default `true`), boolean:* toggle to use the image in the header of the news post. If set to `false`, the author can for example use a different images for the news announcement on the home page and for the news post itself (needs to be specified manually then). | `false` | 
| *tags* | *optional, array of strings* | `["award", "poster", "conference"]` |
| *teaser* | *optional, string:* short description of the news | `"Members of our group were awarded for their posters"` |
| *visible* | *optional (default `true`), boolean* | `false` |
| *createBanner* | *optional (default `false`), boolean:* toggle to display banner about the news | `true` |
| *autoHideBanner* | *optional (default `true`), boolean:* toggle to setup display timer | `true` |
| *autoHideBannerAfter* | *optional (default `30`), integer or string (in days):* number of days for which is the banner supposed to be displayed on the website | `45` |
| *icon* | *optional (default `"solar:clipboard-list-bold"`), string:* specific ID of the icon from [Iconify](https://icon-sets.iconify.design/) (iconsets currently installed in the project: [Solar](https://icon-sets.iconify.design/solar/?keyword=solar), [Remix Icon](https://icon-sets.iconify.design/ri/?keyword=ri), [Huge Icons](https://icon-sets.iconify.design/hugeicons/?keyword=huge), [Material Design Icons](https://icon-sets.iconify.design/mdi/?keyword=mdi), [OpenSearch UI](https://icon-sets.iconify.design/oui/?keyword=oui), [Fluent UI System Icons](https://icon-sets.iconify.design/fluent/?keyword=fluent)) to be used next to the title | `"fluent:book-24-filled"` |

> **NOTE:** The definition of these fields can be found in the TypeScript file `/src/content.config.ts`. The definitions of the loading schemas follow the syntax of [Zod 4](https://zod.dev/api).

The header can look something like this (it's a block between two `---` separators right in the beginning of the file):

```md
---
title: "Les Houches 2025"
date: "2025-03-01"
image: "/news/les-houches-2025.WebP"
useImageInHeader: true
tags: ['leshouches', 'school', 'group']
teaser: "Our entire group attended the winter school and follow-up workshop in Les Houches (FR)."
createBanner: true
autoHideBannerAfter: 14
---

<!-- Here starts the Markdown code (i.e. content) -->
```

The rest of the file can be just a Markdown code (which is compatible also with basic HTML code). The basic features of Markdown can be found on this external website: [https://www.markdownguide.org/cheat-sheet/](https://www.markdownguide.org/cheat-sheet/).

All news are displayed on the home page bottom ([`mama-group.cz`](https://mama-group.cz)) and also on their dedicated webpage News ([`mama-group.cz/news`](https://mama-group.cz/news)). The later also supports RSS 2.0 feed for a majority of RSS feed readers (just click the RSS icon next to the headline to open a RSS XML file and add the website URL into the feed reader) as expanded upon below.


# Step-by-step guide

## Creating an example event

A creation of the file `src/content/news/004-example.md`:

```md
---
title: "Example"
date: "2025-06-28"
image: "kitten.jpg"
tags: ['website',]
teaser: "This is just an example!"
createBanner: true
autoHideBanner: true
autoHideBannerAfter: 30
visible: true
---

You are now looking at an example of a news post.

Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
```

with an image file `kitten.jpg` saved at `public/news/` produces the following news post:

[[https://raw.githubusercontent.com/wiki/MichalPt/astro-mamagroup-web/images/news-post-01.png|alt=news-post]]

that will be listed, besides the home page, at the [`mama-group.cz/news/`](https://mama-group.cz/news):

[[https://raw.githubusercontent.com/wiki/MichalPt/astro-mamagroup-web/images/news-list-01.png|alt=news-list]]

The news post will also produce the following banner on the top of each webpage visible for 30 days since the `publishDate`, i.e. till 27 July 2025, and it will appear in the main page carousel where are being displayed 3 most recent news posts:

[[https://raw.githubusercontent.com/wiki/MichalPt/astro-mamagroup-web/images/news-banner-01.png|alt=news-banner]]

## Adding RSS feed

Here is an example of a RSS feed using free RSS feed Google Chrome/Mozilla Firefox/MS Edge extension [*feeder.co*](https://feeder.co):

[[https://raw.githubusercontent.com/wiki/MichalPt/astro-mamagroup-web/images/news-rss-01.png|alt=news-rss]]