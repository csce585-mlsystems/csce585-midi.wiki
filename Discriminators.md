## Description of discriminator models
Discriminator models are trained on sets of notes contained in measures. They are given several measures for context, and then predict the set of notes likely to appear in the next measure.

## How discriminators are used in generation
![Seed File](https://github.com/user-attachments/assets/7b6cc2c3-956e-4160-9048-5523a91ab1e6)

**If you specify to use a discriminator model during generation, the following will happen during the generation process:**

A seed is passed to the generator model. You can compare this to the prompt you send when using an LLM. The generator outputs logits, which represent each token's likelihood of occurring next given the sequence passed as input. The generator then sends these logit values to the discriminator model via the "apply_discriminator_guidance" function. Along with the logits, other details like how many context measures to use, the int_to_note mapping of the tokens, the guidance strength, the notes generated so far, and the dataset.

This function then extracts all of the notes out of the given sequence and creates a tensor to hand to the discriminator model. Tokens are then turned into raw MIDI pitches. For example, 42 = "C4" on the piano, so 44 = "D4". Discriminator models are trained with raw MIDI pitch numbers like this.

Basically, we figure out all of the notes contained in each context measure, which would look something like

> [C4, E4, G5, E5...]

(replace the note names with their respective MIDI pitches). All of these context measures are converted to a tensor and fed into the discriminator model. The discriminator then outputs a list of notes it thinks is likely to appear in the next measure. The function then boosts the logits (increases their likelyhood) corresponding to notes that appeared in the discriminator's output. 