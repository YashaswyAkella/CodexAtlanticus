# Leonardo da Vinci's works from Codex Atlanticus

https://yashaswyakella.github.io/CodexAtlanticus/

Leonardo da Vinci's machines from the Codex Atlanticus, rebuilt as interactive 3D models next to the original drawings, plus a browser for every page of the Codex. English and Italian.

- **Organised in sections**, like a product site: Automata, Flight, War, Building, Water, Workshop, Music & Science, Architecture & Nature, Notes, and All pages. Each section has its own landing page with its machines and its pages of the Codex, and the larger sections are split into groups (guns, catapults, cranes, pumps, gears, clocks and so on).
- **386 machines** in 3D. Each one can be orbited, played, taken apart and rebuilt, shown in X-ray or wireframe, and has its parts labelled.
- **The Codex, page by page**: all 1,119 sheets, front and back (2,243 scans), searchable by folio number, filterable by topic, with the famous pages titled and linked to their 3D model.
- **Ask Leonardo**: a click-only chat with fixed answers about each machine and about the notebooks.
- Two designs: Showroom (light) and Blueprint (dark). Throughout the site each 3D model is shown on top of the sheet Leonardo drew it on.

## Run it

It is a static site: one HTML file and six folders of images. No build step.

- Online: publish the repository with GitHub Pages (Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`). The site appears at `https://<user>.github.io/<repository>/`.
- Locally: serve the folder, for example `python3 -m http.server 8000`, and open `http://localhost:8000`. Opening `index.html` straight from disk also works in most browsers.

An internet connection is needed for Three.js (loaded from cdnjs and jsDelivr), the web fonts, and the large page scans in the Codex viewer, which are loaded from Wikimedia Commons.

Useful links: `index.html#/flight` opens a section, `#crane` a machine, `#/pages/F` the pages on one topic; `?lang=it` sets the language, `?theme=blueprint` the design.

## What is in the folder

| Path | Contents |
|---|---|
| `index.html` | The whole site: styles, 3D builders, texts in both languages, interface |
| `assets/` | Renders of the models used on the home and section pages (19 files) |
| `refs/`, `refs-2/`, `refs-3/`, `refs-4/` | 304 folio scans shown beside the models, and the chat portrait. They are spread over four folders only so that each stays under the 100 files GitHub's website accepts in one upload |
| `codex/sheets/` | 46 sheets of page thumbnails (49 pages each) for the Codex browser |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## How faithful are the models?

Each model is traced from the sheet named under its title, and every machine page has a short "reconstruction note" saying what was read from the drawing and what was added or assumed. Some sheets are finished drawings (the self-propelled cart, the swing bridge, the reciprocating mechanism); others are a few small sketches, and the model follows a published reconstruction, mostly those of the Leonardo3 museum in Milan. 350 of the machines come from a page-by-page survey of the Codex and are traced straight from the scans; most of them have no published reconstruction, so their notes are careful to say which parts are assumed. No complete drawing of the mechanical lion survives, and none of it is in the Codex Atlanticus. Treat the models as illustrations of how each machine is thought to have worked, not as measured replicas.

## Credits

- **Drawings**: Leonardo da Vinci, Codex Atlanticus, Veneranda Biblioteca Ambrosiana, Milan. Scans from Wikimedia Commons, category "Codex Atlanticus (codex-atlanticus.it)", marked there as public domain (faithful reproductions of two-dimensional public-domain works). Chat portrait: the Turin self-portrait, also from Wikimedia Commons.
- **Reference list of machines and readings of the sheets**: [Leonardo3 Research Center](https://www.leonardo3.net/en/l3-research-center/l3-collection/); Mark Rosheim's reconstruction of the robot knight; Wikipedia; Museo Leonardiano, Vinci. Each machine page lists its own sources.
- **3D**: [Three.js](https://threejs.org/) r128 (MIT licence).
- Models, texts and site built with Claude (Anthropic).

Whether a faithful photograph of an old drawing is itself protected differs from country to country. If you reuse the scans, check the rules that apply where you are.
