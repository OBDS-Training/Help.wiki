## Content sub-directory

The contents of the documentation pages are stored in the sub-directory `content/en/docs/`.

## Minimal pages

At a minimum, a new page of documentation can be created as an arbitrarily named Markdown file that contains a YAML header.

Those markdown files can be organised within sub-directories, that typically represent sub-sections of documentation.

Example of a YAML header:

```
---
title: "First connection"
description: "Connecting to the MRC WIMM CCB high-performance computing (HPC) cluster for the first time."
lead: "Connecting to the MRC WIMM CCB high-performance computing (HPC) cluster for the first time."
date: 2020-10-06T08:48:57+00:00
lastmod: 2020-10-06T08:48:57+00:00
draft: false
images: []
menu:
  docs:
    parent: "ssh"
weight: 210
toc: true
---
```

The fields `description` and `lead` are typically given the same information, a one-sentence summary of the section.

The fields `date` and `lastmod` can be left out of date, as they are not currently used.

The field `menu: docs: parent:` must be set to the same value for all pages that belong to the same section of documentation.

The field `weight:` must be set to a unique value that controls the ordering of pages within and between sections.
The ordering of pages controls the automatically generated links at the bottom of each page, to the previous page
and the next page.

* Smaller values of `weight` appear earlier in the earlier pages of the documentation.
* So far, the digit in the hundreds is kept the same for all the pages in the same section of the documentation,
  and the digit in the tens is used to order pages within each section.

The field `toc` controls the presence of a table of content within each page of documentation.

## Pages that include images

A page of documentation that includes images is organised as a sub-directory that contains a file named `index.md` and the files that contain the images that are included in that page.

For instance, instead of a file named `topic.md`, create a sub-directory and a file named `topic/index.md`.

Then, place the files that contain the images inside that same directory.

Images can be embedded in the page using the Markdown syntax below:

```
![Alternate text.](image.png)
```

* The square brackets contain alternate text that will be displayed if the image cannot be displayed.
* The round brackets contain the name of the image file to display.

So far, captions are written using the following syntax:

```
<p align='center'><i>Figure caption.</i></p>
```

* This HTML snippet displays the caption as a paragraph that is centered under the image.

## Sections

New sections of documentation can be created as sub-directories that include a file named `_index.md`.

That file must include only a YAML header. 

For example:

```
---
title: "SSH"
description: "SSH Doks."
lead: ""
date: 2020-10-06T08:49:15+00:00
lastmod: 2020-10-06T08:49:15+00:00
draft: false
images: []
weight: -10
---
```

Notably:

* The `weight` controls the order of menu links in the navigation menu on the left.
  For some reason, in this case, sections are ordered in decreasing weight.
  A workaround is to use negative weights until this issue is resolved.
