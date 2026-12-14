---
title: "How to Import Notes from Bear to FSNotes on Mac"
linkTitle: "From Bear"
description: "Learn how to migrate from Bear to FSNotes on Mac using Markdown or TextBundle, preserving your notes, images, attachments, and tags."
date: 2026-12-12
slug: import-from-bear
weight: 2
aliases: ["/blog/2026/12/12/import-from-bear/"]
draft: false
---

To move your notes from Bear to FSNotes on Mac, export them as **TextBundle** files, then choose **File → Import** in FSNotes. TextBundle keeps the Markdown text and its attachments in a single package. If your notes contain only text, you can export them as Markdown (.md). Both formats are available in the free version of Bear.

## 1. Export your notes from Bear

1. To keep your tags, enable **Keep tags during export** in **Bear → Settings → General**.
2. Hold **⌘** and click the notes you want to export. To export all your notes, open **Notes** in the sidebar, click the note list, and press **⌘A**.
3. Choose **File → Export Notes…** (**⇧⌘S**).
4. Choose **TextBundle** for notes with images, PDFs, or other attachments, or **Markdown** for text-only notes. Save the export in a separate folder.

See also [Bear export instructions](https://bear.app/faq/export-your-notes/).

## 2. Import the files into FSNotes

1. Open FSNotes and select the destination folder in the sidebar.
2. Choose **File → Import**.
3. Open the export folder and select the `.textbundle` or `.md` files. You can select multiple files at once.
4. Click **Open**. FSNotes copies the selected files into your notes folder. Select each `.textbundle` package as a whole to keep its attachments with the note.

You can also use Finder to copy the exported files directly into a folder FSNotes already uses. To locate that folder, right-click an existing note in it and choose **Reveal in Finder**.  

## 3. Check your imported notes

- **Text and attachments.** Open a few notes with images and PDFs. If you imported only `.md` files and attachments are missing, export those notes from Bear again as TextBundle and import the packages.
- **Tags.** With **Keep tags during export** enabled, Bear keeps hashtags in the Markdown text. With inline tags enabled, FSNotes recognizes tags such as `#work` and `#projects/client`. For a Bear tag with spaces, such as `#meeting notes#`, FSNotes reads only `#meeting`. Rename it to `#meeting-notes` to keep it as one tag.
- **Links between notes.** Try a few links written as `[[Note Title]]` and make sure you imported the notes they point to. A link starting with `bear://` still opens Bear. To link to the imported note in FSNotes, replace it with `[[Note Title]]` using the title of the imported note.  

Keep your original notes in Bear until you’ve checked the import.

## Why switch from Bear to FSNotes?

FSNotes is a fast, local-first Markdown notes app for Mac and iPhone. Your notes are stored as regular files, giving you full control over your data. FSNotes supports Markdown, TextBundle, nested tags, and iCloud synchronization, without a recurring subscription.
