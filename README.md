# jack-pan-ai.github.io

Source of <https://jack-pan-ai.github.io>, a one-page personal site in English and Chinese.

There is no build step. Everything is in `index.html`; the photo is `images/avatar.jpg`.

## Editing

- **Text:** each piece of text appears twice, once with `lang="en"` and once with `lang="zh"`. Update both.
- **Add a paper:** copy an `<article class="pub">` block in the Publications section and edit it. Newest goes first.
- **Colors:** edit the variables in `:root` at the top of the `<style>` block.

The page opens in the visitor's browser language. Link to a specific one with `?lang=en` or `?lang=zh`.

## Preview and publish

Open `index.html` in a browser to preview. GitHub Pages publishes whatever is on the published branch.

## License

MIT, see [LICENSE](LICENSE).
