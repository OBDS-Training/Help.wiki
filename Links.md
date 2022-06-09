## Internal links

Cross-references within pages of this documentation can be formatted as follows:

```
[Help]({{< relref "contact" >}})
```

In this example, `"contact"` is the basename of the file `docs/help/contact.md`.
This syntax should only be used for pages named unambiguously.

Alternatively, to link directly to a header in a page, use the following format.

```
[Link text][link-definition]

[link-definition]: relative/path/to/page#anchor
```

Specifically:

* The link text is usually set to the title of the target page
* The link definition is an arbitrary name defined once in the page, and cross-referenced one or more times in the page.
* Link definitions are grouped together at the bottom of each Markdown file.

round brackets contain the URL of the link, as a relative path to the relevant file
  (e.g. `../other/page#anchor`).
  The URL may include anchors to directly point to the relevant header in the
  target web page, where applicable.

## External links

Links to external website (i.e., any web page that is not part of this documentation) are formatted as follows:

```
[Link text →][link-definition]

[link-definition]: url#anchor
```

Specifically:

* The arrow symbol is added as a visual cue of the external link.
  The arrow has no programmatical meaning for the link, it is purely
  a visual addition to the link text.
* The link text is usually set to the title of the web page at that URL.
* The URL is typically the `https` or `http` address taken from the web browser.
  The URL may include anchors to directly point to the relevant header in the
  target web page, where applicable.
* Link definitions are grouped together at the bottom of each Markdown file.
