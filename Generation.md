
<img width="2260" height="1036" alt="graphic of generation pipeline" src="https://github.com/user-attachments/assets/23ca0f90-9a89-4bfb-9f39-4347a320332f" />


## Arguments
- **--model_path:** path to trained model checkpoint
- **--model_type:** architecture of the model (gru, lstm, etc.)
- **--seq_length:** input sequence length (must match training)
- **--generate_length:** how many tokens to generate
### [Sampling args](https://www.ibm.com/docs/en/watsonx/saas?topic=prompts-model-parameters-prompting)
- **--temperature:** sampling temperature
- **--k:** top k value for top k sampling
- **--p:** top p value for top p sampling
- **--strategy:** sampling strategy (greedy, top_k, top_p, random)
### Discriminator Guidance (Optional)
- **--discriminator_path:** path to trained discriminator model
- **--discriminator_type:** type of architecture of the discriminator being used
- **--guidance_strength:** strength of guidance from the discriminator during generation (default 0.5)
- **--context_measures:** number of measures used as context for the discriminator
### Seed Selection (optional)
**View [this](https://github.com/csce585-mlsystems/csce585-midi/wiki/Seeds#seed-selection:~:text=Preprocessing-,Seeds,-Seed%20Control) for more information.**

- **--seed_file:** path to the MIDI file you want to use as a seed (currently the file must be in the preprocessed data)
  - if I have time, I will change this where you can import any MIDI file you want and use it as a seed
- **--seed_style:** pick whether to use random seed, or smart seed selection (random, smart)
  - pick a seed by different qualities, **which is different than using a seed_file!!!!!**
- **--pitch_preference:** desired pitch range (low, medium, high)
- **--complexity:** number of unique pitches (simple, medium, complex)
- **--seed_length:** length of seed (short, medium, long)

## Description
Generate MIDI files using your chosen model and generation methods. MIDI files are automatically evaluated and logged after being created so that you can easily collect and maintain data about model output.