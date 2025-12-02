## Downloading Dependencies
Please use:
```
# if you don't already have uv installed:
pip install uv

uv sync
```
to make sure you have all necessary dependencies.

## Dealing With CUDA
If you're running on the cloud, you might need to make sure that cuda is available. I used this command to check if my AWS EC2 instance had cuda:
```
python -c "import torch; print(torch.cuda.is_available())"
```

From running that command, I saw that CUDA wasn't available, so I used:
```
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu128
```

You have to consult [this](https://pytorch.org/get-started/locally/) to figure out which version of torch you need. Please use this command to figure out which version of cuda you have. After running the command below and referring to the linked website, you can figure out which index-url to use when installing.
```
nvidia-smi
```

## Steps to get torch that works with CUDA
Here are the following commands I had to use to make sure my torch allowed CUDA when running on a linux server:
```
uv sync
source .venv/bin/activate
python -m ensurepip
python -m pip uninstall torch torchvision torchaudio

# I was using a GH200 Nvidia GPU, so I needed torch that works with CUDA 12.8
python -m pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu128
```

This has been a nightmare to deal with. Eventually, I'd like to have different list of dependencies for different platforms. Currently, though, the above steps are the easiest way to resolve this problem.

## Troubleshooting
Please attempt using the following in the command line if you're having issues:
```
python -m <the command you want to use>
```

I had to do this on some machines to install uv and pytorch.