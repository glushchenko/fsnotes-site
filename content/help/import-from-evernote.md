---
title: "Import Evernote Notes into FSNotes on Mac"
description: "Export Evernote notebooks as ENEX, convert them to Markdown, and open the converted folder in FSNotes."
date: 2026-12-14
weight: 6
---

## Export your notebooks

In the Evernote desktop app, select a notebook or a group of notes and choose **Export** from the menu. Select **ENEX** and include the **Tags** attribute if you want it in the export. For a library with multiple notebooks, export each notebook to its own named file so you can identify the groups during conversion. [Evernote export guide](https://help.evernote.com/hc/en-us/articles/209005557-Export-Notes-and-Notebooks-as-ENEX-or-HTML)

## Convert ENEX to Markdown

1. Create a separate vault in Obsidian. Under **Settings → Community Plugins**, install and enable the official **Importer** plugin.
2. Open **Importer**, select **Evernote (.enex)**, and choose the exported file. Review the preview, then complete the conversion. Repeat for the other notebooks. [Obsidian’s Evernote conversion guide](https://obsidian.md/help/import/evernote)
3. In FSNotes, choose **File → Add External Folder…** and select the converted vault folder. Leave the generated folders and attachments in place.

Check several imported notes with attachments and internal links. If a tag exists only in the converted note’s properties, add it as an inline hashtag such as `#work` in the note body to make it available to FSNotes’ inline tag scanner.
