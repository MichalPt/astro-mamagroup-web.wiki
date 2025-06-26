# Quick guide

To change or add content to the outreach website you need to update the `outreach.json` file located in `/src/content/mancal-outreach` directory.

The JSON file is designed as an array of entries corresponding to individual outreach classes/series of presentations/public lectures.

```json
[
    {
        ... outreach 1 ...
    },
    {
        ... outreach 2 ...
    },
    ...
]
```

Each entry is a dictionary with the following supported keywords as shown on an example:

```json
{
        "sectionTitle": "Interviews",   // mandatory: Title of a section
        "sectionVisible": true,   // optional, boolean, default true: Toggles visibility of the entire section
        "sectionContent": [   // mandatory, array of dictionaries
            {
                "subsectionTitle": "Neuron Fund for Support of Science",   // mandatory: Title of a subsection
                "subsectionVisible": true,   // optional, boolean, default true: Toggles visibility of the entire subsection
                "subsectionContent": [   // mandatory, array of dictionaries
                    {
                        "title": "Vědci pod mikroskopem",   // mandatory: Name of the lecture/video
                        "linkUrl": "https://www.youtube.com/watch?v=CIazghKaBlA",   // mandatory, URL string: URL of the video (only YouTube currently supported)
                        "date": "",   // optional, string in the format "YYYY-MM-DD": date displayed next to the video link
                        "type": "video",   // optional, string, supported are "video", "pdf", "website", "other" (default value "other"): type of the content
                        "visible": true,   // optional, boolean, default true: Visibility of an individual lecture/video
                        "language": "Czech",   // optional, string (default value "Czech"): language of the content
                        "label": "",   // optional: So far not implemented
                        "tags": [],   // optional, array of strings: tags/keywords for the lecture/video 
                        "description": ""   // optional: Description of the lecture/video (no length limit)
                    },
            ]
        },
    ]
}
```

> ***IMPORTANT:*** The JSON file parser is sensitive to hanging commas after the last array and dictionary entries! Having a comma there may result into a parsing error!
>
> VS Code is automatically checking for that and highlighting the extra commas by a red wiggly line.

