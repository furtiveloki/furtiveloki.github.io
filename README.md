# furtiveloki.github.io

Personal site for Furtive Loki, live at <https://furtiveloki.dev/>. The home page introduces me and links to my write-ups, code and videos.

- Home page (`/`): this repository.
- GitHub Universe 2026 write-up (`/universe-2026/`): [furtiveloki/universe-2026](https://github.com/furtiveloki/universe-2026).

Words and photos are licensed CC BY-NC 4.0; see the [licence details](https://github.com/furtiveloki/universe-2026/blob/main/LICENSE.md).

## Updating the home page

- **New article:** add a card at the top of the Writing section in `index.html`, in the article's own main colour.
- **New project:** add it once it's released, isn't a fork and meets the [engineering standards](https://github.com/furtiveloki/engineering-standards).
- **Social preview:** `img/social.jpg` is a 1200×630 screenshot of the top of the page. Retake it when that part changes.
- **Colours:** near-black, violet and cyan, taken from the fox logo (`img/icon.png`). The dark background, Mona Sans type, rounded corners and pill buttons match the articles.

## Checks

GitHub Actions run on every push and pull request to `main`, and weekly: CodeQL scans the workflows, and lychee checks every link and image. Dependabot keeps the pinned actions current.
