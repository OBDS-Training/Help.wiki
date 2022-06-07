## Contents sub-directory

The contents of the documentation pages are stored in the sub-directory `content/en/docs/`.

## Minimal

At a minimum, a new page of documentation can be created as an arbitrarily named Markdown file that contains a YAML header.
For instance:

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

* Smaller values of `weight` appear earlier in the earlier pages of the documentation.
* So far the digit in the hundreds is kept the same for all the pages in the same section of the documentation,
  and the digit in the tens is used to order pages within each section.

The field `toc` controls the presence of a table of content within each page of documentation.
