# Guy's Bookshop

Source for guysbookshop.com. Built with Hugo (0.158 or later) and the FolioGrid theme, which is included in `themes/`.

Preview: `hugo server`

Add a contemporary book: `hugo new content --kind contemporary books/some-title.md`

Add a guided classic: `hugo new content --kind classic books/some-title.md`

`read = true` puts the "We've read it" badge on a book (a `finished` date does too). `take` holds our own opinion, shown as "Our take" at the top of its page. For a book we gave up on, write a `take` and leave `read` out. Books with neither get a "Recommended" badge automatically.

Add a What We're Reading Now entry: `hugo new content --kind reading reading/some-title.md`. When you finish the book, move the file to `content/books/` and:

- replace the text with your review
- remove `status`, add `finished = 2027-01-15` (the day you finished) and set `date` to the same day
- add `categories` (genres), `tags` (shelf) and `aliases = ["/reading/some-title/"]`

It then shows under Recently Read, and on its genre pages, its shelf, All Books and search. For a book that already has a listing, add `finished` and the review to that listing instead and delete the reading entry.

Add an article: `hugo new content articles/some-title.md`.

Genres are `categories`; the contemporary/classics shelf is `tags`.

Fill in the fields, write the text, and delete the `draft = true` line. Pushing to `main` publishes the site.

Covers load from Open Library when a listing has `cover = <cover ID>`. To find an ID, open the edition on openlibrary.org, right-click its cover, and copy the image address: it's the number after `/b/id/`. If Open Library has no good cover, use the publisher's image address instead, in quotes (Penguin Random House: `https://images.penguinrandomhouse.com/cover/<ISBN>`). Without that line, or if the image fails to load, the site shows a cover drawn from the title, author and first genre. Social sharing previews always use the drawn cover.

To use your own image instead, remove `cover`, set `featureimage = "/images/file.jpg"` and put the file in `static/images/`.

Tile backgrounds are a wave pattern in two colours from the cover: `tones = ["#background", "#lines"]`. Left out, the genre default in `layouts/partials/book-tile.html` is used. The pattern is `assets/patterns/waves.svg`.

The contact form (About page and footer) posts to the Formspree address in `contactForm` in `hugo.toml`. Leave it empty to hide the form.

Homepage text: `content/_index.md`. Menus and homepage blocks: `hugo.toml`.

The theme is MIT licensed. The logo is `assets/logo.svg`, set in Young Serif. The cover font (Archivo Black) and Young Serif are under the SIL Open Font License 1.1.

The Index page builds itself from `bookauthor`, using the last word as the last name. Where that is wrong, or a book has two authors, add `indexas = ["Last, First", "Last, First"]`.
