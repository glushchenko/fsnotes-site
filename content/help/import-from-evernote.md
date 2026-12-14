---
title: "Import Evernote Notes into FSNotes on Mac"
linkTitle: "From Evernote"
description: "Export Evernote notebooks as ENEX, convert them to Markdown, and open the converted folder in FSNotes."
date: 2026-12-14
weight: 6
---

Evernote exports notebooks as `.enex` files. Convert the export to Markdown with Yarle, a standalone Evernote converter, then open the converted folder in FSNotes.

## Export your notebooks

In the Evernote desktop app, open **Notebooks** and choose **••• → Export Notebook…** next to the notebook you want to move. Select **ENEX** and enable **Tags** if you want the export to include them. For multiple notebooks, name each export after its notebook. Evernote can split large exports into multiple files. Convert every file it creates. [Evernote export guide](https://help.evernote.com/hc/en-us/articles/209005557-Export-Notes-and-Notebooks-as-ENEX-or-HTML)

## Convert ENEX to Markdown

1. Download the macOS desktop version of [Yarle](https://github.com/akosbalasko/yarle/releases).
2. Open Yarle and select your exported `.enex` files. Choose **StandardMD** as the output format and select an empty output folder.
3. Run the conversion. Keep the generated Markdown files and attachment folders together. [Yarle documentation](https://github.com/akosbalasko/yarle)

## Open the converted notes in FSNotes

1. In Finder, copy the entire output folder to the location where you want to keep your notes. Copying the folder as a whole preserves the paths to attachments. Choose a location inside iCloud Drive if you want the files there.
2. In FSNotes, choose **File → Add External Folder…** and select the copy. FSNotes works with the files in that location.
3. Open a few notes and check their images, attachments, and links to other notes.

Check your links between notes and tags in the sidebar. If a tag exists only in the converted note’s properties, add it to the note body as an inline hashtag such as `#work` and make sure inline tags are enabled in FSNotes.
