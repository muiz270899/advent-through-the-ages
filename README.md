# Advent Through the Ages

Two thousand years of Catholic commentary on the readings for the **Second Sunday of Advent, Year B** (December 6, 2026) — gathered from the Church Fathers, the medieval doctors, and the modern magisterium in a single, self-contained web page.

**Live app:** https://muiz270899.github.io/advent-through-the-ages/

![Advent Through the Ages](docs/screenshots/hero.png)

## The readings covered

- **Isaiah 40:1–5, 9–11** — "Comfort, comfort my people"
- **Psalm 85:9–14** — "Mercy and truth have met"
- **2 Peter 3:8–14** — "Waiting for the day of the Lord"
- **Mark 1:1–8** — "The voice in the wilderness"

## Features

- **Reading tabs** switch between the four lectionary passages, each with verse-by-verse sections and a short thematic introduction.
- **Era filter** narrows the commentary to one period — Apostolic (c. 30–150), Patristic (c. 150–750), Medieval (c. 750–1200), Scholastic (c. 1200–1500), or Modern (c. 1500–present).
- **Timeline strip** places every named author on a two-thousand-year axis.
- **Quote / Summary badges** on every entry: a *Quote* is a direct quotation transcribed from the cited edition; a *Summary* is an editorial paraphrase whose wording is ours and whose thought is the author's. Every entry names its author, dates, era, and a verifiable primary source, with a link to a public-domain or official edition where one is available.

Twenty-nine commentary entries in total, from St. Clement of Rome and Origen to St. Bernard of Clairvaux, St. Thomas Aquinas, Pope Benedict XVI, and Pope Francis.

## Screenshots

Full page:

![Full page](docs/screenshots/full-page.png)

## Running it

The whole application is one file, `index.html`, with no build step and no dependencies. Open it in any browser, or serve the folder with any static file server. The live version is published with GitHub Pages from this repository.

## Adding commentary

All content lives in the `READINGS` object inside the page's script. Add an entry with the existing fields — `author`, `dates`, `era`, `role`, `source`, `url`, `type` (`"quote"` or `"summary"`), and `body` — and the era filter, the reading tabs, and the timeline update automatically.

## Sources and editions consulted

- [New Advent — Church Fathers](https://www.newadvent.org/fathers/)
- [Christian Classics Ethereal Library](https://www.ccel.org/)
- [Vatican.va — papal documents](https://www.vatican.va/content/vatican/en.html)
- [Liturgy of the Hours, Office of Readings](https://www.ibreviary.com/)
- *Catena Aurea* of St. Thomas Aquinas (on Mark)

This is a study aid, not a critical edition. Readers preparing texts for publication, preaching, or catechesis should always consult the cited editions in full.

## Provenance

The single-file application was drafted by an AI assistant at the maintainer's direction for the poidh bounty "Explore 2,000 years of Catholic commentary on Advent" (Base bounty 1572). The maintainer extracted the code, verified it, and repaired four transcription defects — missing escape characters in seven verse-text fields, two unescaped quotation marks in one entry, and two dropped closing lines — without changing any wording of the content. The rendered page was then tested entry by entry against the source text.

## License

Released under the [MIT License](LICENSE).
