# microgpt

A learning repository for GPT architecture, beginning with Andrej Karpathy's [microgpt article](https://karpathy.github.io/2026/02/12/microgpt/) and [original gist](https://gist.github.com/karpathy/8627fe009c40f57531cb18360106ce95). Each numbered directory is a snapshot for study; keep the baseline intact and put future architectural changes in new directories, documenting what changed and why. The version numbers are learning milestones, not package releases.

- `0.0.0-karpathy/microgpt.py` — upstream pure Python scalar autograd, training and sampling, retrieved from [this gist revision](https://gist.githubusercontent.com/karpathy/8627fe009c40f57531cb18360106ce95/raw/14fb038816c7aae0bb9342c2dbf1a51dd134a5ff/microgpt.py). The web text rendering used to retrieve it omits some blank lines; executable code is unchanged.
- `data/` — local datasets; `runs/` — local checkpoints. Both are ignored by Git.

## [Original CPU baseline](./0.0.0-karpathy/)

Requires Python 3 and internet access the first time. From the repository root:

```sh
cd 0.0.0-karpathy
python3 microgpt.py
```

The script downloads the names dataset as `input.txt` in the current directory, trains for 1,000 single-document steps and prints 20 samples. It does not save a checkpoint. Its Python scalar arithmetic runs on the CPU, regardless of the GPU installed.
