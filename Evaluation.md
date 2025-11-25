## Metrics
**evaluate.py** takes a MIDI file and calculates the following:
- note density
- pitch range
- average polyphony
- number of notes

## Logging
The following are stored for each MIDI file that gets created

in **/logs/{dataset_name}/midi/output_midis.csv**
- timestamp
- output_file
- strategy
- generate_length
- temperature
- k
- p
- model_path

in **/logs/{dataset_name}/midi/evaluation_log.csv**
* output_file
* num_notes
* duration
* note_density
* pitch_range
* avg_polyphony
