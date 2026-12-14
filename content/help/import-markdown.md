---
title: "Import Markdown Files into FSNotes on Mac"
linkTitle: "Markdown files"
description: "Import Markdown and TextBundle files or add an existing folder of notes to FSNotes."
date: 2026-12-14
weight: 1
---

## Copy files into FSNotes

1. In FSNotes, select the destination folder in the sidebar.
2. Choose **File → Import**.
3. Select one or more Markdown files (`.md` or `.markdown`) or TextBundle packages (`.textbundle`), then click **Open**.

FSNotes copies the selected files into the destination folder. For a TextBundle note, select the package itself so its attachments stay with the note. [TextBundle support in FSNotes](https://github.com/glushchenko/fsnotes/wiki/Containers)

## Open an existing folder of notes

To work with a folder of Markdown files in place, choose **File → Add External Folder…** and select the folder. FSNotes uses the files in that folder, so edits you make in the app affect those files.

If your Markdown files link to images or PDFs using relative paths such as `images/photo.jpg`, keep those files in the same locations relative to the notes. To bring the collection into a new location, copy the whole folder in Finder first, then add the copy to FSNotes. Open a few notes afterward to check that images and links work.

If you are exporting from Bear, follow the [Bear migration guide]({{< relref "import-from-bear.md" >}}) to keep attachments and tags.
