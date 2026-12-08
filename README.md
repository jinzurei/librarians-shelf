# The Librarian's Shelf

A personal book recommendation blog spanning spiritual wisdom, historical non-fiction, and science - curated by a librarian. *"The right book at the right moment can change the architecture of a person's interior life."*

**Live site:** <https://jinzurei.github.io/librarians-shelf/>

![The Librarian's Shelf](images/covers/librarianimage02.webp)

## Features

- **Curated collection** - every title lives in a hand-written `data/books.json` catalog with covers, summaries, and metadata
- **Browse & filter** - explore the shelf by territory: the spiritual, the historical, and the scientific
- **Long-form articles** - dedicated article pages rendered dynamically from the catalog
- **Reading list** - save books to a personal list persisted with `localStorage`
- **Book widget & carousel** - reusable components for featuring titles across pages
- **Newsletter signup** - with a dedicated thank-you page
- **SEO & social ready** - Open Graph and Twitter Card meta tags on every page

## Built With

- Vanilla HTML5, CSS3, and JavaScript (ES modules) - no frameworks
- Custom design system: Playfair Display & Lora typography over a deep library-green palette
- Fully static - deployable anywhere with no build step

## Pages

| Page | Description |
| --- | --- |
| `index.html` | Home - featured carousel and the librarian's welcome |
| `browse.html` | Browse and filter the full catalog |
| `articles/article.html` | Dynamic long-form article view (`?id=…`) |
| `reading-list.html` | The visitor's saved reading list |
| `newsletter-thanks.html` | Newsletter confirmation page |
| `siteplan.html` | Original design plan: audience, colors, typography, wireframes |

## Running Locally

Serve the folder with any static file server (ES modules require HTTP):

```bash
npx serve .
# or
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.

---

*Final project for WDD 231 (Web Frontend Development I). Originally developed in [jinzurei/wdd231](https://github.com/jinzurei/wdd231).*
