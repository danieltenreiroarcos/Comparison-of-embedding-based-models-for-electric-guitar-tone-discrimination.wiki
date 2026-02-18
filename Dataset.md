# Dataset

## Dataset used: EGFxSet (Electric Guitar Effects dataset)

This project uses **EGFxSet**, a dataset of electric guitar recordings captured with **real hardware effects**, designed for MIR tasks involving guitar tone/effects.

### Official resources

- Dataset website: https://egfxset.github.io/
- Zenodo record: https://zenodo.org/records/7044411
- ISMIR 2022 late-breaking demo paper (PDF): https://archives.ismir.net/ismir2022/latebreaking/000006.pdf 

---

## How the dataset is represented in this repository

The dataset structure and labels used in the experiments are defined in:

- `egfxset_index.csv`

This index includes (columns):

- `path`: local path to each audio file
- `tone`: effect/tone label (e.g., a specific pedal/effect setting)
- `pickup`: pickup configuration label
- `tone_pickup`: combination of tone || pickup
- `string`, `fret`, `midi_pitch`: performance/pitch-related metadata

In the uploaded index, there are **8,947 rows** (audio items).