#### Quick rundown on training arguments
You can pick from the following to customize your generator model:

- "**--dataset**" choices are:
    - **naive** (default) - Each note (or chord) in the dataset is represented by one token. This is the simplest tokenization method in this project.
    - **miditok** - Uses Miditok [REMI](https://miditok.readthedocs.io/en/latest/tokenizations.html) tokens. Each note or chord is represented by multiple tokens (which describe the pitch, duration, location within the measure, etc.). This gives more context to the models.
    - **miditok_augmented** - Takes the tokens created by miditok preprocessing, then transposes each song to multiple different keys. This is useful for small datasets like the Nottingham dataset. This greatly increases the size of the dataset and allows the model to learn the same song in multiple keys. This is intended to help the model learn to generalize more and to avoid overfitting.

- **--model_type:**
    - [**lstm** (default)](https://www.geeksforgeeks.org/deep-learning/deep-learning-introduction-to-long-short-term-memory/) - Long Short-Term Memory is a type of RNN that is ideal for capturing "long-term dependencies in sequential data" (according to linked article). LSTMs "use memory cells that keep information over longer periods"
    - [**gru**](https://www.geeksforgeeks.org/machine-learning/gated-recurrent-unit-networks/) - Gated Recurrent Unit network are another type of RNN which is also good for "tasks with sequential data". Gating helps the model to "remember important information while discarding irrelevant details."
    - [**transformer**](https://www.geeksforgeeks.org/machine-learning/getting-started-with-transformers/) - Transformers use self-attention to understand context. They have proven very useful for natural language processing.
- **--epochs** - Number of training epochs
- **--batch_size**
- **--lr** - Learning Rate
- **--max_batches** - Used to limit batches per epoch for quick testing
- **LSTM AND GRU Parameters:**
    - **--embed_size** - Size of input vector
    - **--hidden_size** - Hidden layer size (#neurons per hidden layer)
    - **--num_layers** - Number of recurrent layers
    - **--dropout** - dropout rate
- [**Transformer Parameters:**](https://huggingface.co/blog/not-lain/tensor-dims)
    - **--d_model** - Model dimension
    - **--nhead** - Number of attention heads
    - **--dim_feedforward** - Feedforward layer dimension
- **Optimization and Validation:**
    - **--subsample_ratio** - Ratio of dataset to use for training (--subsample_ratio=1.0 uses all of the training data)
    - **--val_split** - Amount of the dataset to use for validation. Using --val_split=0.5 will result in the model being trained on the first (#sequences * 0.5) sequences. At the end of each epoch if val_split=0.5, the model is then evaluated on it's performance on the second half of the dataset. This is used to see if the model is overfitting during training (if it is generalizing, it should be able to keep lowering it's validation loss).
    - **--patience** - Allows early stoping if validation loss has increased. If you set --patience=3 then the training would quit after 3 epochs of increasing validation loss. I had to include this to prevent models from taking days to train on my laptop (they were all overfitting).
- **Checkpointing:**
    - **--checkpoint_dir** - Directory to save checkpoints. I had to include this when I was using Google Colab to save my models to Google Drive.