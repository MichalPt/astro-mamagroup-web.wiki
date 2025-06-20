The information about the group and its members is stored in a single JSON file `/src/content/group.json`.

The JSON structure follows the following scheme:

| KEYWORD | DESCRIPTION | EXAMPLE |
| :--- | :--- | :--- |
| ***name*** | *mandatory, string* | `"Dobran Krása"` |
| ***position*** | *mandatory, string:* sorting by position is currently supported for the following position in the corresponding order: `"group co-leader"`, `"postdoc"`, `"PhD student"`, `"collaborator"`, `"secretary"` | `"group co-leader"` |
| *path* | *optional, string:* simplified person name to be used in the URL path | `"maymeeting"` |
| *photo* | *optional (default value `"profile-img.png"`), string:* filename of the profile photo stored in `/src/assets/profile_photos/` folder, supported image extensions: `.jpg`, `.jpeg`, `.png`, `.webp`, `.gif` | `"profile-img.png"` |
| *active* | *mandatory, boolean or string* | `False` |
| *years* | *mandatory, a single year, a list of years, or a list of dictionaries in the format `{ "from": YYYY, "to": YYYY}`:* years for which the person was member of the group | `[{"from":2011, "to":2018}, {"from":2025, "to":" "}]` |
| *email* | *optional* | `"matteo.bruschi@matfyz.cuni.cz"` |
| *orcid* | *optional:* numerical part of the ORCID code | `"0000-0001-7838-0363"` |

> **NOTE:** The JSON file `group.json` is being proccessed directly on the webpage generating Astro files in `/src/pages/group` folder. Namely `index.astro` (overview of the entire group) and `[path].astro` (personal website) files. As of now, the JSON file is not currently being parsed by a TypeScript code that would be validating types of the input types.

Here is an example of a single entry in `group.json` file which is a list of such entries:

```json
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
        ...
    },
    ...
]
```