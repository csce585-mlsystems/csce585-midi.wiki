## logs/generators
### logs/generators/midi
The following are stored for each MIDI file that gets created. This allows you to keep data on all output from all models easily.

in **/logs/generators/{dataset_name}/midi/output_midis.csv**
- timestamp
- output_file
- strategy
- generate_length
- temperature
- k
- p
- model_path

in **/logs/generators/{dataset_name}/midi/evaluation_log.csv**
* output_file
* num_notes
* duration
* note_density
* pitch_range
* avg_polyphony

### logs/generators/{dataset_name}/models
Data is logged each time a new model gets trained. This makes it easy to keep track of all of the different training configurations you've used.

in **logs/generators/{dataset_name}/models/models.csv**
* timestamp
* model_type
* dataset
* vocab_size
* seq_length
* batch_size
* epochs
* learning_rate
* device
* num_params
* embed_size
* hidden_size
* num_layers
* dropout
* final_loss
* min_loss
* max_loss
* loss_std
* train_time_sec

Training losses arrays and training summaries are also saved in logs/generators/{dataset_name}/models as .npy and .txt files respectively.

## logs/discriminators
**train_summary.csv** holds training data for discriminator models.