## Website contents

The contents of the documentation pages are stored in the sub-directory `content/en/docs/`.

## Sections

New sections of documentation can be created as sub-directories that include a file named `_index.md`.

That file must include only a YAML header. 

For example:

```
---
title: "Connect to CCB"
description: "Connecting Doks."
lead: ""
date: 2020-10-06T08:49:15+00:00
lastmod: 2020-10-06T08:49:15+00:00
draft: false
images: []
weight: 10
---
```

Notably:

* The field `title` controls the title of the collapsible menu in the navigation menu on the left.
* The field `weight` controls the order of menu links in the navigation menu on the left.
