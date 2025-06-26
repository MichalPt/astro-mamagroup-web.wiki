# Quick guide

The information about the group and its members is stored in a single JSON file `/src/content/group.json`.

The JSON file is designed as an array of individual entries representing the group members, both recent and past. 

```json
[
    {
        ... person 1 ...
    },
    {
        ... person 2 ...
    },
    ...
]
```

The entries have the following scheme and supported keywords:

| KEYWORD | DESCRIPTION | EXAMPLE |
| :--- | :--- | :--- |
| ***name*** | *mandatory, string* | `"Dobran Krása"` |
| ***position*** | *mandatory, string:* sorting by position is currently supported for the following position in the corresponding order: `"group co-leader"`, `"postdoc"`, `"PhD student"`, `"collaborator"`, `"secretary"`. Other positions are placed at the end of the member list. | `"group co-leader"` |
| ***active*** | *mandatory, boolean or string:* Is the person still active member of the group? | `False` |
| ***years*** | *mandatory, a string or a number as a single year (`"2017"`), a list of years (`[2015, "2020"]`), or a dictionary/list of dictionaries in the format `{ "from": YYYY, "to": YYYY}`:* years for which the person was member of the group | `[{"from":2011, "to":2018}, {"from":2025, "to":" "}]` |
| *path* | *optional (default value is slugified surname), string:* simplified person name to be used in the URL path | `"krasa"` |
| *photo* | *optional (default value `"profile-img.png"`), string:* filename of the profile photo stored in `/src/assets/profile_photos/` folder, supported image extensions: `.jpg`, `.jpeg`, `.png`, `.webp`, `.gif`. Files with different extensions won't be matched and found. | `"profile-img.png"` |
| *email* | *optional* | `"matteo.bruschi@matfyz.cuni.cz"` |
| *orcid* | *optional:* numerical part of the ORCID code | `"0000-0001-7838-0363"` |

> **NOTE:** The JSON file `group.json` is being proccessed directly on the webpage-generating Astro files in `/src/pages/group` folder. Namely `index.astro` (overview of the entire group) and `[path].astro` (personal websites) files. As of now, the JSON file is not currently being parsed by a TypeScript code that would be validating types of the input types so using unsopported types may cause unspecific errors.

Here is an example of a single entry in `group.json` file:

```json file="group.json"
[
    {
        "name": "Matteo Bruschi",
        "position": "postdoc",
        "path": "bruschi",
        "photo": "",
        "active": "True",
        "years":{
            "from":2024, 
            "to":""
        },
        "email": "matteo.bruschi@matfyz.cuni.cz",
        "orcid": "0000-0001-7838-0363"
    },
    {
        ... person 2 ...
    },
    ...
]
```

> ***IMPORTANT:*** The JSON file parser is sensitive to hanging commas after the last array and dictionary entries! Having a comma there may result into a parsing error!
>
> VS Code is automatically checking for that and highlighting the extra commas by a red wiggly line.