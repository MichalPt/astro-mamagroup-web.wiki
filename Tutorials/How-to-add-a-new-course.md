In order to create a new course, you need to create a new JSON file in the directory: `/src/content/mancal-teaching/NewCourse.json` or `/src/content/maly-teaching/NewCourse.json`. 

The JSON file has to follow specific structure to be properly processed by the loader and static path generator:

| FIELD | DESCRIPTION | EXAMPLE |
| :--- | :--- | :--- |
| ***courseName*** | *mandatory, string* | `"Awards for posters"` |
| ***date*** | *mandatory, string or an array of strings (from-to) in the format YYYY-MM-DD* | `["2026-05-10", "2026-05-14"]` |
| *group* | *optional, string:* category of the event (creates a folder) | `"maymeeting"` |
| *tags* | *optional, array of strings* | `["award", "poster", "conference"]` |
| *visible* | *optional (default `true`), boolean* | `false` |
| *createBanner* | *optional (default `false`), boolean:* toggle to display banner about the news | `true` |
| *autoHideBanner* | *optional (default `true`), boolean:* toggle to hide the banner after the event ends  | `true` |
| *icon* | *optional (default `"ri:team-fill"`), string:* specific ID of the icon from [Iconify](https://icon-sets.iconify.design/) (currently installed iconsets are: [Solar](https://icon-sets.iconify.design/solar/?keyword=solar), [Remix Icon](https://icon-sets.iconify.design/ri/?keyword=ri), [Huge Icons](https://icon-sets.iconify.design/hugeicons/?keyword=huge), [Material Design Icons](https://icon-sets.iconify.design/mdi/?keyword=mdi), [OpenSearch UI](https://icon-sets.iconify.design/oui/?keyword=oui), [Fluent UI System Icons](https://icon-sets.iconify.design/fluent/?keyword=fluent)) to be used next to the title | `"fluent:book-24-filled"` |

> **NOTE:** The definition of these fields can be found in the TypeScript file `/src/content.config.ts`. The definitions of the loading schemas follow the syntax of [Zod 4](https://zod.dev/api).


```json
{
    "courseName": "My Course",   // mandatory: Name of the course
    "courseCode": "XYZ123",   // optional: Code of the course as specified in SIS
    "courseDescription": "The course is about very useful stuff.",   // optional: Description of the course
    "language": "Czech",   // mandatory: Language of the course
    "semester": "winter",   // optional, default "winter", supported values are "winter", "summer", "both"
    "courseVisible": true,   // optional, boolean, default true: Toggles visibility of the course
    "showDates": true,   // optional, boolean, default true: Toggles visibility of all dates next to videos
    "content": [   // mandatory, array of dictionaries
        {
            "sectionTitle": "Introduction",   // mandatory: Title of a section
            "sectionVisisble": true,   // optional, boolean, default true: Toggles visibility of the entire section
            "sectionContent": [   // mandatory, array of dictionaries
                {
                    "subsectionTitle": "Introduction and historical excursions",   // mandatory: Title of a subsection
                    "subsectionVisible": true,   // optional, boolean, default true: Toggles visibility of the entire subsection
                    "subsectionContent": [   // mandatory, array of dictionaries
                        {
                            "title": "Intro",   // mandatory: Name of the lecture/video
                            "videoUrl": "https://www.youtube.com/watch?v=iVhrEiETIIk",   // mandatory, URL string: URL of the video (only YouTube currently supported)
                            "pdfName": "",   // optional, a string (gets automatically transformed into an array) or an array of strings: The filename(s) of a PDF or any other media appended to the lecture/video
                            "visible": true,   // optional, boolean, default true: Visibility of an individual lecture/video
                            "label": "",   // optional: So far not implemented
                            "tags": [],   // optional, array of strings: Tags/keywords for the lecture/video 
                            "description": ""   // optional: Description of the lecture/video (no length limit)
                        },
                    ]
                },
            ]
        },
    ]
}
```
