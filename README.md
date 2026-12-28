# Guy's Bookshop

Source for guysbookshop.com. Built with Hugo (0.158 or later) and the FolioGrid theme, which is included in `themes/`.

Preview: `hugo server`

Add a contemporary book: `hugo new content --kind contemporary books/some-title.md`

Add a guided classic: `hugo new content --kind classic books/some-title.md`

Genres are `categories`; the contemporary/classics shelf is `tags`.

Fill in the fields, write the text, and delete the `draft = true` line. Pushing to `main` publishes the site.

Covers load from Open Library when a listing has `cover = <cover ID>`. To find an ID, open the edition on openlibrary.org, right-click its cover, and copy the image address: it's the number after `/b/id/`. Without that line, or if the image fails to load, the site shows a cover drawn from the title, author and first genre. Social sharing previews always use the drawn cover.

To use your own image instead, remove `cover`, set `featureimage = "/images/file.jpg"` and put the file in `static/images/`.

The illustrated backdrops are in `assets/scenes/`, three per genre. Business, biography and development don't have their own yet, so they borrow the literature scenes.

Homepage text: `content/_index.md`. Menus and homepage blocks: `hugo.toml`.

The theme is MIT licensed. The cover font, Archivo Black, is under the SIL Open Font License 1.1.
