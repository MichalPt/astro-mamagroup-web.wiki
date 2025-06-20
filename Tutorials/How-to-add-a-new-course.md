# Quick guide 

The best practise to create a website for a new course is to create a folder with a JSON file in the directory: `/src/content/mancal-teaching/new-course-name/anything.json` or `/src/content/maly-teaching/new-course-name/anything.json`. 

> **IMPORTANT:** The folder name is used as a slug in the URL path. Even though there are safety measures that ensure the path will be always valid, please use something reasonable, unique, and don't use special symbols like `/\><;?:!#`.

The folder needs to have the following structure:

    /src/content/mancal-teaching
                         └── /my-awesome-course-I
                                    ├── /files
                                    │      ├── lecture-1.pdf
                                    │      └── lecture-2.pdf
                                    └── file.json

This example would produce a webpage `www.mama-group.cz/mancal/teaching/my-awesome-course-i` with an overview of lectures following the content of the `file.json` file and the lecture notes from `/files` folder can be linked to individual lectures using just their filename.

> **NOTE:** The loader searches the parent directory for any JSON file and uses the first part of its path using slash (`/`) as a delimiter. So, if you place the JSON file directly to lets say `/mancal-teaching`, the JSON filename will be used in the course URL path. If you create a folder (**recommended**) and place the JSON file there (optionally alongside a `/files` directory for some lecture notes), the folder name will be used instead and the JSON file name will be discarded.

The JSON file has to follow specific structure to be properly processed by the loader and static path generator:

```json
{
    "courseName": "The Theory of Everything",   // mandatory: Name of the course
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
                    "subsectionTitle": "Historical context",   // mandatory: Title of a subsection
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

> **NOTE:** The definition of the loading scheme can be found in the TypeScript file `/src/content.config.ts`. The definitions of the loading schemes follow the syntax of [Zod 4](https://zod.dev/api).

> **INSIDER NOTE:** As mentioned in the project structure overview, only files and media stored in the `/public` folder are downloadable and have their own URL assigned. For simplicity and ease of use though, the lecture notes/media stored in the `/src/.../course-name/files` folder will still be downloadable and behave exactly as if they were placed in the `/public` folder. That is because they all get copied there during building the project on the server. The script that carries out this operation can be found in `/src/integrations/copy-files.js` and it is passed to Netlify backend as a integration in the `astro.config.ts`.
