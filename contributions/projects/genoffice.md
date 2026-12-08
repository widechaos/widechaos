# GenOffice

[← All projects](../README.md) · [Upstream repository](https://github.com/genspark-ai/genoffice)

| Status | Contribution |
| :--- | :--- |
| **Merged** | **[Renderer cleanup on window close · #3126](https://github.com/genspark-ai/genoffice/pull/3126)**<br>I fixed GenOffice so closing a window destroys its tab renderers and any renderer preloaded for the next tab. Regression tests cover both. |
| **Merged** | **[Tracked deletions inside field results · #3097](https://github.com/genspark-ai/genoffice/pull/3097)**<br>I fixed DOCX revision handling so accepting changes removes deleted text inside field results and rejecting changes restores it. Synthetic DOCX regressions cover both outcomes. |
| **Merged** | **[Markdown link shortcuts · #3062](https://github.com/genspark-ai/genoffice/pull/3062)**<br>I restored Ctrl-click and Cmd-click for external links in the Markdown editor. Browser tests also cover leaving the document open on a plain click. |
| **Merged** | **[Tracked-deleted field instructions · #3070](https://github.com/genspark-ai/genoffice/pull/3070)**<br>I preserved deleted cross-reference, index, citation, and contents field instructions when saving an edited DOCX paragraph. Round-trip tests cover the four field types and the exact XML of an untouched paragraph. |
| **Merged** | **[Default save directory fallback · #3046](https://github.com/genspark-ai/genoffice/pull/3046)**<br>I kept a configured save folder usable when Electron cannot resolve Documents. If the app needs a default folder and that lookup fails, it tries the GenOffice folder under the home directory. |
| **Merged** | **[Reading position after saving · #3033](https://github.com/genspark-ai/genoffice/pull/3033)**<br>I removed the forced scroll to the caret when a manual save reloads a document. The regression tests also checked that the selection and formatting were preserved. |
| **Merged** | **[Hyperlink frame and document location · #2982](https://github.com/genspark-ai/genoffice/pull/2982)**<br>I preserved imported hyperlink attributes through nearby text edits, including the editor save path and distinct adjacent links. Real DOCX round trips and editor regressions pass; native Word was not tested. |
| **Merged** | **[Literal dollars in lists and shapes · #2979](https://github.com/genspark-ai/genoffice/pull/2979)**<br>I kept dollar sequences literal when saving numbering labels and the first text in shapes without body properties. Synthetic package and text-generation regressions verify exact text on reopen. |
| **Merged** | **[Picture links in nested header parts · #2978](https://github.com/genspark-ai/genoffice/pull/2978)**<br>I resolved picture relationships beside nested header and footer parts so external target edits retain the embedded image. Real package regressions verify links, PNG bytes and untouched content. |
| **Merged** | **[Pictures with empty relationship roots · #2976](https://github.com/genspark-ai/genoffice/pull/2976)**<br>I expanded self-closing empty relationship roots before appending header or footer picture targets. Real package round trips verify image relationships and reopening while preserving untouched parts. |
| **Merged** | **[Fast wheel zoom gesture context · #2923](https://github.com/genspark-ai/genoffice/pull/2923)**<br>I moved fast fixed-notch recognition into the shared classifier and removed the Docs-only bypass so varying Ctrl/Cmd swipe tails stay suppressed. Synthetic regressions cover Docs, Sheets and Slides; native input hardware was not tested. |
| **Merged** | **[Comments on PDF text markups · #2896](https://github.com/genspark-ai/genoffice/pull/2896)**<br>I exposed saved comments on Highlight, Underline, Squiggly and StrikeOut annotations and preserved their original identity through replies, edits, deletion and save/reopen. Real PDF-byte regressions verify the four supported types; no native Preview or Acrobat session was tested. |

[All 2026 contributions and scope notes](genoffice/2026.md)
