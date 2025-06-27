In order to customize group member's personal webpage you can create a markdown (`.md`) or Astro (`.astro`, which can can be thought of as a fancy HTML file) file named the same as the `"path"` argument of the person's entry in the group JSON file. The `{path}.{md,astro,html}` file shall be created in the folder `src/content/custom/`.

> ***NOTE:*** By the term *personal website* is  meant a webpage generated for each group member (both current and past) from the `group.json` file (located at `src/content/`). By default, the URL of such path is generated from person's surname but providing a `"path"` value is preferred. The website by default contains a profile image, name, surname, contact info, or ORCID number. 

The content of those files will be directly displayed below the default header of the personal website.


## Examples


### Customizing personal website using an Astro file

By creating a file named `ptacek.astro` in the directory `src/content/custom/` will apply the customm content to the personal webpage of Michal Ptáček. That is given by the following JSON entry in the `group.json` file:

```json
    {
        "name": "Michal Ptáček",
        "position": "PhD student",
        "path": "ptacek",                 // this specifies the filename
        "photo": "michal-ptacek-300.jpg",
        "active": "True",
        "years":{
            "from":2023, 
            "to":""
        },
        "email": "michal.ptacek@matfyz.cuni.cz",
        "orcid": "0009-0006-0879-4943"
    },
```

The following content of the Astro file (which is an HTML file with a JSX preamble located between two --- markers that are mandatory for each Astro file):

```html
---
const pdfPath = "/public/group/ptacek/resonances-2022.pdf";

const videos = [
    {
        title: "Quantum Theory of Resonances",
        url: "https://www.youtube.com/watch?v=example1",
        description: "an introduction to the quantum theory of resonances.",
    },
    {
        title: "Advanced Quantum Mechanics",
        url: "https://www.youtube.com/watch?v=example2",
        description: "a deep dive into advanced topics in quantum mechanics.",
    },
];
---

<center>Welcome to the customized part of my webpage!</center>

<div class="mx-auto flex flex-col items-center content-center mt-4">
    Here is a project file that I'm planning to expand on in the future.

    <h2 class="title">Quantum Theory of Resonances</h2>
    <div class="resize-y overflow-auto">
        <object data={pdfPath} type="application/pdf" width="800px" height="500px">
            <embed src={pdfPath}>
                <p>This browser does not support PDFs. Please download the PDF to view it: 
                    <a href={pdfPath}>
                        Download PDF
                    </a>
                    .
                </p>
            </embed>
        </object>
    </div>

    <div class="mt-8 text-xl">You can also visit YouTube channels that I'm co-author of:</div>
    <ul class="list-disc">
        {videos.map((video) => (
            <li class="mt-2">
                <a href={video.url} target="_blank" class="text-accent-base hover:underline">
                    {video.title}
                </a>
                &mdash; {video.description}
            </li>
        ))}
    </ul>
</div>
```

will produce this personal website:

[[https://raw.githubusercontent.com/wiki/MichalPt/astro-mamagroup-web/images/custom-example-astro-01.png|alt=astro-example]]



### Customizing personal website using a MarkDown file

The following `ptacek.md` file will produce the following customiyed website:

```md

# Welcome to the customized part of my webpage!

Here is a project file that I'm planning to expand on in the future.

## Quantum Theory of Resonances

<div class="mb-8">
    <object data="https://mama-group.cz/group/ptacek/resonances-2022.pdf" type="application/pdf" width="800px" height="500px">
        <embed src="https://mama-group.cz/group/ptacek/resonances-2022.pdf" type="application/pdf" width="800px" height="500px" />
        <p>This browser does not support PDFs. Please <a href="https://mama-group.cz/group/ptacek/resonances-2022.pdf">Download PDF</a> to view it.</p>
    </object>
</div>

## You can also visit YouTube channels that I'm co-author of:

- [Open Quantum Sytems](https://www.youtube.com/@openqsl2665) &mdash; a channel dedicated so far to nonlinear optical spectroscopy and quantum optics

- [(Quantum) Strangeness](https://www.youtube.com/@QuantumStrangeness) &mdash; a popular science channel about quantum physics, its history and basic concepts

```

[[https://raw.githubusercontent.com/wiki/MichalPt/astro-mamagroup-web/images/custom-example-astro-01.png|alt=astro-example]]

