# Guy's Bookshop

Source for guysbookshop.com. Built with Hugo (0.158 or later) and the FolioGrid theme, which is included in `themes/`.

Preview: `hugo server`

Add a contemporary book: `hugo new content --kind contemporary books/some-title.md`

Add a guided classic: `hugo new content --kind classic books/some-title.md`

Add a What We're Reading Now entry: `hugo new content --kind reading reading/some-title.md`. Set `status` to "Reading now" or "Finished"; when you finish a book, update the same entry with the review and a new date.

Add an article: `hugo new content articles/some-title.md`.

Genres are `categories`; the contemporary/classics shelf is `tags`.

Fill in the fields, write the text, and delete the `draft = true` line. Pushing to `main` publishes the site.

Covers load from Open Library when a listing has `cover = <cover ID>`. To find an ID, open the edition on openlibrary.org, right-click its cover, and copy the image address: it's the number after `/b/id/`. Without that line, or if the image fails to load, the site shows a cover drawn from the title, author and first genre. Social sharing previews always use the drawn cover.

To use your own image instead, remove `cover`, set `featureimage = "/images/file.jpg"` and put the file in `static/images/`.

Tile backgrounds are a wave pattern in two colours from the cover: `tones = ["#background", "#lines"]`. Left out, the genre default in `layouts/partials/book-tile.html` is used. The pattern is `assets/patterns/waves.svg`.

The contact form (About page and footer) posts to the Formspree address in `contactForm` in `hugo.toml`. Leave it empty to hide the form.

Homepage text: `content/_index.md`. Menus and homepage blocks: `hugo.toml`.

The theme is MIT licensed. The logo is `assets/logo.svg`, set in Young Serif. The cover font (Archivo Black) and Young Serif are under the SIL Open Font License 1.1.
