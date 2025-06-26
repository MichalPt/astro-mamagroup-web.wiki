# Quick guide 

The best practise to create a website for a new course is to create a folder with a JSON file in it inside the directory `/src/content/mancal-teaching` or `/src/content/maly-teaching`. 

> **IMPORTANT:** The folder name is used as a slug in the URL path. Even though there are safety measures that ensure the path will be always valid, please use something reasonable, unique, and don't use special symbols like `/\><;?:!#`.

The folder should ideally have the following structure:

    src
    └── content
        └── mancal-teaching
            └── my-awesome-course-XIV
                ├── content.json
                └── files
                    ├── lecture-1.pdf
                    └── lecture-2.pdf
                 

This example would produce a webpage `www.mama-group.cz/mancal/teaching/my-awesome-course-xiv` with an overview of lectures following the content of the `content.json` file. The lecture notes from `/files` folder can be linked to individual lectures using the `"pdfName"` keyword (complete list of JSON file mandatory and optional keywords are listed below) and **just their filename** (no further path is needed!).

If creating also the `/files` subfolder for lecture notes or any other media, please ensure they all have unique filenames!

> **NOTE:** What actually goes on behind the curtain ... The collection loader searches the parent directory (e.g. `/mancal-teaching`) for any JSON file and uses the last part of its path using a slash (`/`) as a delimiter. 
>
> So, if you place the JSON file directly to lets say `/mancal-teaching`, the **JSON filename** will be used in the course URL path (but appending files to the lecture won't be supported!). 
>
>If you create a folder (***recommended***) as described above and place the JSON file there (optionally alongside a `/files` directory for some lecture notes or other media), the **folder name** will be used instead and the JSON file name will be technically discarded.


## JSON file structure

The JSON file has to follow specific structure to be properly processed by the loader, static path generator, and webpage renderer. Here is an example with all supported keywords:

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
                            "date": "",   // optional, string in the format "YYYY-MM-DD": date displayed next to the video link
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

> ***IMPORTANT:*** The JSON file parser is sensitive to hanging commas after the last array and dictionary entries! Having a comma there may result into a parsing error!
>
> VS Code is automatically checking for that and highlighting the extra commas by a red wiggly line.

> **NOTE:** The definition of the loading scheme can be found in the TypeScript file `/src/content.config.ts`. The definitions of the loading schemes follow the syntax of [Zod 4](https://zod.dev/api).

> **INSIDER NOTE:** As mentioned in the project structure overview, only files and media stored in the `/public` folder are directlz downloadable and have their own URL assigned. 
>
> For simplicity and ease of use though, the lecture notes or media stored in the `/src/.../course-name/files` folder will still be downloadable and behave exactly as if they were placed in the `/public` folder. That is because they all get automatically copied there during building the project on the server. The script that carries out this operation can be found in `/src/integrations/copy-files.js` and it is passed to Netlify server as an integration in the `astro.config.ts`.
>
> The target destination for the copied files is for example `/public/content/mancal-teaching/quantum-optics-i/files/lecture-1.pdf` which will then be accessible through a URL `www.mama-group.cz/content/mancal-teaching/quantum-optics-i/files/lecture-1.pdf`.
