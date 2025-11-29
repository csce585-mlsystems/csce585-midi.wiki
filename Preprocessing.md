
![training_diagram](https://github.com/user-attachments/assets/010d66c2-21bb-45df-8b7d-868af66da597)

**Quick note:**
I was trying to preprocess a large dataset with around 30,000 MIDI files, but preprocessing is taking a was long time. I was using AWS EC2 with Deep Learning Base AMI with Single CUDA (Amazon Linux 2023).

## Preprocessing Options
- Naive
- Miditok (REMI)
- Measure Dataset

**Naive:**
Notes and chords are all assigned integers as IDs. No further information about the notes is turned into tokens (each file is represented as a bunch of notes in order without any information on duration or velocity).

- **I had to make some changes to speed up naive preprocessing because it was taking too long for larger datasets. Now, chords are turned into several single notes that take place after each other. An example is a G major chord becoming [B, D, G] (they get sorted to be in order alphabetically, which is just an inversion of the same chord).**

- Had to switch to using [**symusic**](https://github.com/Yikai-Liao/symusic) instead of [music21](https://github.com/cuthbertLab/music21) for naive preprocessing. Music 21 was taking so long that it wasn't possible to use any large datasets.

- Another big issue I had with naive tokens was my incorrect way of preprocessing. I was basically taking all notes from all songs and turning them into one long sequence of notes. Then from there, I was making sequences by having a sliding window over all the notes with a step of 1. This was likely causing the massive overfitting and poor music quality, as well as the absolutely insane number of batches during each epoch required for even small datasets. I've changed this to work by saving each song as a separate sequence (which is obvious in hindsight). Sampling methods can instead be called during training, allowing samples to be taken from songs via the same sliding window process.

**Miditok:**
Notes (not chords) are taken from the MIDI file and are tokenized with miditok's REMI (revamped MIDI tokenizer). Data about each note's duration, velocity, etc. are all tokenized. This means that each note requires multiple miditok tokens to be represented.

**Measure Dataset:**
Each measure is represented by all of the notes that it contains. This allows discriminators to be trained to predict a list of notes that are likely to appear in the next measure.

## How to use

The path to your dataset is the relative path to the directory holding the MIDI FILES or a directory holding a bunch of subdirectories with 
MIDI files in them. Some of the datasets I tried had a /data directory which had a bunch of subdirectories holding MIDI files like /data/aa /data/ab , etc.


Each tokenization method has a respective script in the /utils/ directory. You can call them individually in the terminal with:
```
# assume these were entered from within the main /csce585-midi directory
python utils/preprocess_miditok.py --dataset <path to your dataset> --output_dir <path to where you want output to go>
python utils/preprocess_naive.py --dataset <path to your dataset> --output_dir <path to where you want output to go>
python utils/measure_dataset.py --dataset <path to your dataset> --output_dir <path to where you want output to go>
```

## Preprocess All
There's also a bash script to run all three of these. **Don't use the --dataset when you run this. Just place the path after you call the file:**
```
./utils/preprocesss_all.sh <path to data>
```

**Please make sure that you don't already have any directories in data named:**
- "data/{DATASET_NAME}_naive"
- "data/{DATASET_NAME}_miditok"
- "data/{DATASET_NAME}_measure_dataset"

**The names above are automatically created by preprocess_all.sh . Use each preprocessing file individually if you'd rather name them yourself.**

## Augmentation
I got rid of miditok_augmented because it didn't make much sense in hindsight. I exchanged it for a script called **augment_dataset.py**
The purpose of this file is to make it easy to quickly increase the size of whatever dataset you're working with. Essentially, you can imagine that if you have two songs in your dataset, this file will take each file, turn it into tokens, then transpose all of the notes up or down to a different key, saving each transposition as a new sequence. 

If you had two songs and transposed them each +1 and +2, you would basically have the two originals + each transposition for each song (2 transpositions * 2 songs) = 2 + 4 = (6 total sequences).

**You will use your output directory in the future for things like:**
```
python utils/augment_dataset.py --input_dir data/aria/data --output_dir data/aria_naive_augmented --token_type naive
python training/train_generator --dataset data/aria_naive_augmented --model_type lstm
```

**This file takes:**
- an input directory: path to MIDI files
- output_dir (it will create it in /data if it doesn't already exist)
  - this is where the tokenized sequences, vocab, config file, etc. will go
  - you will use this directory in the future for any training, seed selection, etc.
- token_type: naive or miditok
- transpositions: list of transposes you want to apply to the dataset
  - enter them as a list of integers without spaces (1,2) for transposing each midi +1 and +2 semitones