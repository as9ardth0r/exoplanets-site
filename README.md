# exoplanets-site

### Static site presenting manually-vetted exoplanet transit candidates

Generates a browsable static site from the results of the
[exoplanets](https://github.com/as9ardth0r/exoplanets) BLS pipeline:
one illustrated card per examined target, with the human verdict
(binary / variable / marginal / confirmed) on each transit-like
signal.

## What this automates — and what it deliberately doesn't

`generer_site.py` regenerates the stats bar and the "examined targets"
cards in `index.html`, from:
- `resultats_candidats.csv` — RA/Dec/Tmag and total scanned-star counts
- `verdicts.csv` — the human verdict for each visually-checked star
- a folder of raw images (the PNGs produced by `exoplanet_bls_generic.py`)

What it automates: the numbers, the card layout, image cropping. What
it deliberately does **not** automate: the verdict itself and its
justification — that stays a human judgment call, written into
`verdicts.csv` after looking at the plot produced by
`exoplanet_bls_generic.py`.

## Usage

```bash
python3 generer_site.py
python3 generer_site.py --raw-dir folder_with_raw_pngs
```

Expected structure next to this script:

```
index.html
verdicts.csv
resultats_candidats.csv
assets/crop/           (already-cropped images — created if missing)
raw/                   (raw PNGs from exoplanet_bls_generic.py, optional)
```

## License

MIT.
