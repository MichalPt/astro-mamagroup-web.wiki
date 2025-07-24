# Quick guide

In order to create a new event to be displayed on the home page, you need to create a Markdown (or MDX) file in this location: `/src/content/events/NewEvent.md`

> **NOTE (MDX):** The MDX (.mdx) format offers much wider possibilities, such as embedding Astro components, but for the sake of simplicity, we will focus on the Markdown format in this guide. The MDX format is described in the [MDX documentation](https://mdxjs.com/docs/).

The Markdown file has the following fields in the header:

| FIELD | DESCRIPTION | EXAMPLE |
| :--- | :--- | :--- |
| ***name*** | *mandatory, string* | `"Awards for posters"` |
| ***date*** | *mandatory, string or an array of strings (from-to) in the format YYYY-MM-DD* | `["2026-05-10", "2026-05-14"]` |
| *group* | *optional, string:* category of the event (creates a folder) | `"maymeeting"` |
| *tags* | *optional, array of strings* | `["award", "poster", "conference"]` |
| *visible* | *optional (default `true`), boolean* | `false` |
| *createBanner* | *optional (default `false`), boolean:* toggle to display banner about the news | `true` |
| *autoHideBanner* | *optional (default `true`), boolean:* toggle to hide the banner after the event ends  | `true` |
| *icon* | *optional (default `"ri:team-fill"`), string:* specific ID of the icon from [Iconify](https://icon-sets.iconify.design/) (currently installed iconsets are: [Solar](https://icon-sets.iconify.design/solar/?keyword=solar), [Remix Icon](https://icon-sets.iconify.design/ri/?keyword=ri), [Huge Icons](https://icon-sets.iconify.design/hugeicons/?keyword=huge), [Material Design Icons](https://icon-sets.iconify.design/mdi/?keyword=mdi), [OpenSearch UI](https://icon-sets.iconify.design/oui/?keyword=oui), [Fluent UI System Icons](https://icon-sets.iconify.design/fluent/?keyword=fluent)) to be used next to the title | `"fluent:book-24-filled"` |

> **NOTE:** The definition of these fields can be found in the TypeScript file `/src/content.config.ts`. The definitions of the loading schemas follow the syntax of [Zod 4](https://zod.dev/api).

> ***NOTE (banner):*** All banners provide an option to be closed using a cross button on their right side. Upon closing, the banner remains closed for 30 minutes during which the user is able to freely browse the entire website, banner-free. After 30 minutes it reappears.


The header can look something like this:

```md
---
name: "Prague May Summer School 2025"
group: "school"
date: ["2024-06-13", "2024-06-14"]
tags: ["school", "prague"]
createBanner: true
autoHideBanner: true
---

<!-- Here starts the Markdown code (i.e. content) -->
```

The rest of the file can be just a Markdown code (which is compatible also with basic HTML code). The basic features of Markdown can be found on this external website: [https://www.markdownguide.org/cheat-sheet/](https://www.markdownguide.org/cheat-sheet/).

All events are displayed on the home page bottom ([`mama-group.cz`](https://mama-group.cz)) and also on their dedicated webpage News ([`mama-group.cz/events`](https://mama-group.cz/events)). The later also supports RSS 2.0 feed for a majority of RSS feed readers (just click the RSS icon next to the headline to open a RSS XML file and add the website URL into the feed reader) as expanded upon below.

# Step-by-step guide

## Creating an example event

A creation of the file `000-example.md`:

```md
---
name: "Example event"
group: "tutorial"
date: ["2025-06-23", "2025-07-01"]
createBanner: true
autoHideBanner: true
visible: true
tags: ["example","prague"]
---

This is an example of an event!
```

will produce the following post:

[[https://raw.githubusercontent.com/wiki/MichalPt/astro-mamagroup-web/images/events-post-01.png|alt=events-post]]

and the following banner visible till 1 July 2025:

[[https://raw.githubusercontent.com/wiki/MichalPt/astro-mamagroup-web/images/events-banner-01.png|alt=events-banner]]

Besides the home page, the event post will be listed on the two *event group* page `mama-group.cz/events/tutorial` (since `group: "tutorial"`): 

[[https://raw.githubusercontent.com/wiki/MichalPt/astro-mamagroup-web/images/events-list-01.png|alt=events-list-01]]

and the all-including events page [`mama-group.cz/events`](https://mama-group.cz/events):

[[https://raw.githubusercontent.com/wiki/MichalPt/astro-mamagroup-web/images/events-list-02.png|alt=events-list-01]]



## Adding RSS feed

Here is an example of a RSS feed using free RSS feed Google Chrome/Mozilla Firefox/MS Edge extension [*feeder.co*](https://feeder.co):

[[https://raw.githubusercontent.com/wiki/MichalPt/astro-mamagroup-web/images/events-rss-01.png|alt=events-rss]]