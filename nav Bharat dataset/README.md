# Nav Bharat Dataset

Labelled reference images for the CityShield AI vision models. Each subfolder is one class; the folder name is the label.

| Class folder | Images | What it covers |
| :--- | ---: | :--- |
| `road issue/` | 10 | potholes, cracked and broken roads |
| `flood/` | 7 | waterlogged and flooded streets |
| `garbage/` | 5 | garbage accumulation, overflowing bins |
| `animal/` | 6 | stray animals on public roads |
| `public toliet/` | 4 | public toilet condition and upkeep |
| `street light/` | 4 | broken or non-working street lights |

**Total: 36 images across 6 classes.**

## How it is used

- Training and evaluating the multi-class issue classifier in `../cityshield-ai/ai-service/classification/`
- Sanity-checking the hazard detector output against known-good examples
- Demo and documentation screenshots

## Notes

- The folder name `public toliet` is spelled that way in the code and paths — keep it as-is unless you also update every reference.
- Images are kept in the repository for reference. Large raw footage lives in `../video/`, which is git-ignored.
- Add new classes as new folders, then update the classifier's label list to match the folder names exactly.