Make sure to use something like:

```
wget -O aria_midi.tar.gz 'https://huggingface.co/datasets/loubb/aria-midi/resolve/main/aria-midi-v1-unique-ext.tar.gz?download=true'
```

This caused a lot of annoyance when trying to download the file for me. Make sure you use **-O to create a .tar.gz file for it to go into**.
I've been using this aria dataset (which has around 30,000 midi files). I've just been reducing the size to around 10,000 by using commands like:
```
rm -r data/aria/data/c*
```

The files are stored in little subdirectories named things like 'aa', 'ad', 'as', etc. So this is an easy way to get rid of many files at once.

**This is in reference to something I needed to do as detailed on [this](https://github.com/csce585-mlsystems/csce585-midi/wiki/Helpful-Utils#download_small_ariash) wiki page.**