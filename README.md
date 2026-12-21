# A semantic map of Hafez's ghazals, version 2

Live at https://hafezca.github.io/map/. The first version is still at https://hafezca.github.io/.

Each dot is one ghazal. Its place comes from embedding the ghazal's text with a language model and keeping the first two principal components (PCA). The horizontal axis runs from separation and sorrow to union and joy, the vertical one from spiritual seeking to spring and worldly pleasure.

New in this version: tap a dot to read the whole ghazal, search by number or by any phrase, take a random fal, see the nearest ghazals on the map, read the English translation, and share a link to a single ghazal (`#309`). The page also has the video and the posters.

## Files

| path | what |
|---|---|
| `index.html` | the whole page; no build step and no requests to other sites |
| `data/points.js` | each ghazal's place on the map and its opening couplet |
| `data/texts.js` | every ghazal's verses, metre and English translation, loaded after the map |
| `media/` | the reel, the posters and `og.png`, the preview image for shared links |
| `fonts/` | the Vazir UI font and its license |

`data/` and `media/` are written by section 8 of the analysis notebook (`hafez_semantic_map.ipynb`). To preview locally, run `python3 -m http.server` in this folder and open http://localhost:8000.

## Licenses

The page's code is MIT (see `LICENSE`). The verses, metres and numbering in `data/texts.js` come from [Ganjoor](https://ganjoor.net) through [ganjoor-data](https://github.com/ganjoor/ganjoor-data), licensed [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/); that file is shared under the same license. The font's license is in `fonts/LICENSE.txt`.
