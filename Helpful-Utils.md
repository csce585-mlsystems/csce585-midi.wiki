## download_small_aria.sh
```
./utils/download_small_aria.sh
```
downloads the unique version of the aria dataset (around 30,000 MIDI files). 

You can use:

```
./utils/download_small_aria.sh shrink
```
to download the dataset, but have the script delete everything in the downloaded dataset except for 2 of the subdirectories. This is an easy way for testing that everything is working.

> If you want to use a different dataset than aria or nottingham, refer to [this page](https://github.com/csce585-mlsystems/csce585-midi/wiki/Using-Other-Datasets).

## midi_to_seed
This util takes a MIDI file and a directory of preprocessed data. It then tokenizes the MIDI file with the vocab from the preprocessed directory. This is used in generation when the user provides the --seed_midi_file flag.
```
python utils/midi_to_seed.py --midi <path to midi you want to use> --dataset <path to dataset you want to use>
```

All args:
* **--midi:** the path to the midi file you want to tokenize
* **--dataset:** the path to the dataset you want to tokenize the midi with
* **--seq_length:** desired seed sequence length (if not specified it will use the entire file)
* **--output:** path to save the seed sequence at (optional)
