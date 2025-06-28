Welcome to the astro-mamagroup-web wiki!

Here you will find detailed information about navigation in the project, its folders and files. Hopefuly helping you to navigate in the project when some more advanced stuff has to be done.

More user-focused approach to introduce you into the project is via the tutorials where you can find step-by-step (sort of...) cookbooks for some mundane tasks.

Here is a list of some feauture that should be working in all browser, on all devices and screen sizes (with a couple of exceptions). The "MaMa" Research Group website provides the following functionalities and aims:

- To present our research group: topics, areas, and technigues we are interested in and focused on ([Home Page](https://mama-group.cz/))

- To present current news in the group like new articles, new group members, conferences, etc. ([Home Page](https://mama-group.cz/), [News Page](https://mama-group.cz/news/))

    > ***NOTE:*** **3** newest posts are displayed on the interactive carousel on the home page (along with an introduction welcome slide with FMO), **8** newest news posts are displayed on the lower part of the home page in a section titled "News" which is a hyperlink to take you to a complete list of all news ([`mama-group.cz/news`](https://mama-group.cz/news)). The numbers can be changed in the `site.config.ts` config file. The news posts are organized chronologically and grouped by the year of publishing. The dedicated News website also provides filtering the news using *tags* displayed on the right side of the screen (on the bottom on mobile devices).

- To present events organized by our group, by our department, or by the university ([Home page](https://mama-group.cz/), [Events](https://mama-group.cz/events/))

    > ***NOTE:*** **6** newest event posts are displayed on the bottom part of the home page in a section titled "Events" which is a hyperlink to take you to a complete list of all events ([`mama-group.cz/events`](https://mama-group.cz/events)). The numbers can be changed in the `site.config.ts` config file. The event posts are organized chronologically and grouped by the year. The dedicated Events website also provides filtering the news using *tags* displayed on the right side of the screen (on the bottom on mobile devices).

- Provide an overview of current and past group members ([Research Group](https://mama-group.cz/group/)) and provide a personal website for everyone

- Provide more detailed personal websites for the group co-leaders, which include:

    - CV and personal information

    - Updated list of publications

        > ***NOTE:*** The list of publications gets updated each time the webpage is being rebuilt. If the fetch from the ORCID database fails, a cached list of publications from the last fetch is automatically used. Besides that, any visitor of the webpage can trigger a update of the publication lists (by triggering a website rebuilt on the Netlify server) if he knows a password. Please visit the [tutorial page](https://github.com/MichalPt/astro-mamagroup-web/wiki/How-to-refresh-list-of-publications) to learn more.

    - Website dedicated for teaching and courses

        > ***NOTE:*** On all webpages related to courses and teaching, an expandable navigation panel on the right side should be available to help with quickly navigating through different lectures, courses, topics, etc.

- Search utility that can look up phrases, keywords, or tags within the news, events, and courses should be always available on the top right screen corner

- Toggling dark mode of the entire website and all its elements should be available on the top right screen corner

- A banner alert is available for all news and events post and also for any other occasion using a "custom alert" banner (for example to announce stuff regarding holidays, teaching, exams, etc.)

    > ***NOTE:*** All alert banners can be set up to automatically hide after some time period. In case of news posts, you can specify for haw many days from the publish date will the banner be visible. In case of event post, you can enable to hide the banner after the event has ended. Finally, in case on custom alert banners, you can select the exact date at which the banner will stop being displayed on the website. Please see the tutorial pages to learn more about this feature. 


