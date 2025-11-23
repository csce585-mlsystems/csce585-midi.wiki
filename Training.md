## Generator Training Arguments

You can pick from the following to customize your generator model:

--**dataset**:

**naive** (default): Each note (or chord) in the dataset is represented by one token. This is the simplest tokenization method in this project.

**miditok**: Uses Miditok [REMI](https://miditok.readthedocs.io/en/latest/tokenizations.html)
 tokens. Each note or chord is represented by multiple tokens (which describe the pitch, duration, location within the measure, etc.). This gives more context to the models.

**miditok_augmented**: Takes the tokens created by miditok preprocessing, then transposes each song to multiple different keys. This is useful for small datasets like the Nottingham dataset. This greatly increases the size of the dataset and allows the model to learn the same song in multiple keys. This is intended to help the model learn to generalize more and to avoid overfitting.

--**model_type**:

[**lstm** (default)](https://www.geeksforgeeks.org/deep-learning/deep-learning-introduction-to-long-short-term-memory/)
: Long Short-Term Memory is a type of RNN that is ideal for capturing "long-term dependencies in sequential data" (according to the linked article). LSTMs "use memory cells that keep information over longer periods."

[**gru**](https://www.geeksforgeeks.org/machine-learning/gated-recurrent-unit-networks/)
: Gated Recurrent Unit networks are another type of RNN that are also good for "tasks with sequential data." Gating helps the model to "remember important information while discarding irrelevant details."

[**transformer**](https://www.geeksforgeeks.org/machine-learning/getting-started-with-transformers/)
: Transformers use self-attention to understand context. They have proven very useful for natural language processing.

--**epochs**: Number of training epochs

--**batch_size**: Batch size

--**lr**: Learning rate

--**max_batches**: Used to limit batches per epoch for quick testing

### LSTM AND GRU Parameters:

--**embed_size**: Size of input vector

--**hidden_size**: Hidden layer size (#neurons per hidden layer)

--**num_layers**: Number of recurrent layers

--**dropout**: Dropout rate

### [Transformer Parameters:](https://huggingface.co/blog/not-lain/tensor-dims)

--**d_model**: Model dimension

--**nhead**: Number of attention heads

--**dim_feedforward**: Feedforward layer dimension

### Optimization and Validation:

--**subsample_ratio**: Ratio of dataset to use for training (--subsample_ratio=1.0 uses all of the training data)

--**val_split**: Amount of the dataset to use for validation. Using --val_split=0.5 will result in the model being trained on the first (#sequences * 0.5) sequences. At the end of each epoch, if val_split=0.5, the model is then evaluated on its performance on the second half of the dataset. This is used to see if the model is overfitting during training (if it is generalizing, it should be able to keep lowering its validation loss).

--**patience**: Allows early stopping if validation loss has increased. If you set --patience=3 then the training will quit after 3 epochs of increasing validation loss.

### Checkpointing:

--checkpoint_dir: Directory to save checkpoints.

## Discriminator Training Arguments

Discriminators use raw MIDI pitches as their vocab.

--**model_type**: mlp, lstm, transformer

--**data_dir**: relative path to the directory holding the MIDI files you want to train on

--**context_measures**: number of previous measures the model uses as context to predict the next measure

--**epochs**: number of epochs you want to use

--**batch_size**: number of samples processed at once before updating the model's weights

--**lr**: learning rate

--**device**: select the hardware to run training on (**you don't need to worry about this, as it already automatically detects for you**)

--**train_frac**: fraction of training data to use for training the discriminator (0.9 means 90% of of dataset is used for training and remaining 10% is used for validation

--**hidden1**: size of first hidden layer

--**hidden2**: size of second hidden layer

--**embed_size**: size of embedding layer (for lstm and transformer)

--**hiden_size**: size of hidden state (for lstm and tranformer)

--**label_mode**: the prediction task the discriminator is solving (can be pitches or chords)

--**save_intents**: if present, the script will run the trained model over the dataset after training to extract and save intent vectors and chord probabilities