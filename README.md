# The travels of Milo Sawvel

[English](https://fabio-adl.github.io/milo-sawvel/) · [Português](https://fabio-adl.github.io/milo-sawvel/#pt-inicio) · [Español](https://fabio-adl.github.io/milo-sawvel/#es-inicio) · [Français](https://fabio-adl.github.io/milo-sawvel/#fr-inicio) · [Deutsch](https://fabio-adl.github.io/milo-sawvel/#de-inicio)

In March 1979, Pastor Milo C. Sawvel Jr. stood beside an inauguration plaque at an Adventist school in Tiruchirappalli, India. A slide in the Sawvel Collection preserves the scene. On page 4 of the [May 1979 issue of Southern Asia Tidings](https://new.adventistdigitallibrary.org/islandora/southern-asia-tidings-may-1-1979), the same plaque appears at the right of a different photograph of the opening.

<img src="docs/midia/c1140.jpg" width="550" alt="Milo Sawvel beside the school inauguration plaque in Tiruchirappalli">

*India-Cairo-0003.tif, March 8, 1979. Sawvel Collection, Center for Adventist Research.*

The exhibition follows Sawvel’s work with Pathfinders and health education through 95 slides and 33 reproductions from Adventist periodicals. Visitors can follow the [timeline](https://fabio-adl.github.io/milo-sawvel/#en-linha), browse the [album](https://fabio-adl.github.io/milo-sawvel/#en-album) and compare photographs with the [sources](https://fabio-adl.github.io/milo-sawvel/#en-fontes).

## Research collection

[The Kowloon photographs](https://fabio-adl.github.io/milo-sawvel/#en-china) show a school and a church. [Compare the dated records](research/data/Kowloon-October-1978.csv) to see why the proposed October 24–30 visit remains open.

- [Research guide and data index](research/README.md) covers the evidence for each journey, unresolved attributions and 45 CSV files.
- [Image credits](research/data/Sawvel-image-sources.csv) connect each exhibition image to a slide filename or periodical page.
- [Bibliography](research/data/Bibliografia-Sawvel.csv) lists 198 records. [Rescanning priorities](research/data/Redigitalizacao-Sawvel.csv) identify printed images that could benefit from better copies.

The slide scans are working copies. As the Adventist Digital Library catalogs individual slides, add their permanent links to the [image credits](research/data/Sawvel-image-sources.csv) and [exhibition records](docs/credits.js). The original TIFF files remain in the archive. The repository’s [MIT license](LICENSE) covers the software. Consult the credited collections and publishers about reuse of archival images and periodicals.

## Site files

The `gh-pages` branch serves the contents of `docs/` at its root. After editing the site on `main`, publish the updated contents of `docs/` to `gh-pages`. Open [docs/index.html](docs/index.html) locally in a browser with JavaScript enabled, or run `python3 -m http.server 8000 --directory docs` from a local copy of this repository and visit [localhost](http://localhost:8000/). All site assets use relative paths. The research tables sit outside the site directory.
