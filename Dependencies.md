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
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```