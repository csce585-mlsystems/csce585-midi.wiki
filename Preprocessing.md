## Preprocessing Options
- Naive
- Miditok (REMI)
- Miditok Augmented
- Measure Dataset

**Naive:**
Notes and chords are all assigned integers as IDs. No further information about the notes is turned into tokens (each file is represented as a bunch of notes in order without any information on duration or velocity).

**Miditok:**
Notes (not chords) are taken from the MIDI file and are tokenized with miditok's REMI (revamped MIDI tokenizer). Data about each note's duration, velocity, etc. are all tokenized. This means that each note requires multiple miditok tokens to be represented.

**Miditok Augmented:**
Exact same tokenization as normal miditok, but transposes each song into multiple keys. This allows you to increase the size of your dataset. I included this because the Nottingham dataset is small and I had to deal with a lot of overfitting.

**Measure Dataset:**
Each measure is represented by all of the notes that it contains. This allows discriminators to be trained to predict a list of notes that are likely to appear in the next measure.

## How to use

The path to your dataset is the relative path to the directory holding the MIDI FILES or a directory holding a bunch of subdirectories with 
MIDI files in them. Some of the datasets I tried had a /data directory which had a bunch of subdirectories holding MIDI files like /data/aa /data/ab , etc.


Each tokenization method has a respective script in the /utils/ directory. You can call them individually in the terminal with:
```
# assume these were entered from within the main /csce585-midi directory
python utils/preprocess_miditok.py --dataset <path to your dataset>
python utils/preprocess_naive.py --dataset <path to your dataset>
python utils/augment_miditok.py --dataset <path to your dataset>
python utils/measure_dataset.py --dataset <path to your dataset>
```

There's also a bash script to run all three of these. **Don't use the --dataset when you run this. Just place the path after you call the file:**
```
./utils/preprocesss_all.sh <path to data>
```
