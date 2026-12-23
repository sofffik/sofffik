# Sofia

**I build models, data systems and the tools behind them.** I have worked in data and operations research for 25 years, as a
statistician, a machine learning lead, a head of data and an architect. My open projects are lossless compression and
memory-efficient training, written in C, Python and CUDA. I am also a mother of four.

## Models

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./models-dark.svg">
  <img src="./models-light.svg" width="880" alt="Four small animations of kinds of models: a line fitted to noisy data, the shortest route through points, points sorted into groups, and a neural network whose error falls during training.">
</picture>

- **For business:** fraud detection, customer segmentation, recommendations, churn and lifetime value, anomaly detection.
- **Language models:** a 124M-parameter model trained from scratch on a laptop GPU with 6 GB, 936 million tokens so far.
- **Research:** statistical earthquake prediction, for my MSc in Applied Statistics.

## The idea behind the projects

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./idea-dark.svg">
  <img src="./idea-light.svg" width="880" alt="The common idea of the projects: predict what is already known and keep only the difference. Prediction plus difference gives the original data, bit for bit. mlcodec predicts from the base model or the previous checkpoint, mlcodec-replay from the optimizer arithmetic, ffmpeg-dcx from the previous frame, earlier samples and nearby values; dsc-core computes a shared prompt once.">
</picture>

## Projects

| Project | Purpose | Key result |
|---|---|---|
| [**mlcodec**](https://github.com/sofffik/mlcodec) | Lossless compression of model weights, checkpoints, fine-tunes and GGUF repositories | 109 GB of public GGUF repositories reduced to **14.6 %**, given the original float weights; Hugging Face Xet: 81.3 % |
| [**mlcodec-replay**](https://github.com/sofffik/mlcodec-replay) | Bit-exact rollback to any step of a PyTorch training run | **0.92 bytes** per parameter for each BF16 step, against 12 for a full checkpoint |
| [**dsc-core**](https://github.com/sofffik/dsc-core) | GRPO and full fine-tuning of language models on small GPUs | **1.9 times less** GPU memory for a GRPO step than the usual trainer with the same SGD update: 1.76 against 3.38 GiB |
| [**ffmpeg-dcx**](https://github.com/sofffik/ffmpeg-dcx) | Lossless video, audio and float depth codecs for FFmpeg | Video **4-6 % smaller** than x264 in its slowest lossless preset, on 14 clips in 1080p |

`pip install mlcodec`

The repositories whose names end in `-runner` only run automated benchmarks.

## How they work

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./mlcodec-dark.svg">
  <img src="./mlcodec-light.svg" width="880" alt="109 GB of public GGUF repositories: Hugging Face Xet stores 81.3 percent, mlcodec 14.6 percent, given the original float weights.">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./replay-dark.svg">
  <img src="./replay-light.svg" width="880" alt="mlcodec-replay keeps one full copy and a small file for every training step. To go back to step 5 it starts from the full copy and repeats steps 1 to 5; the result is the same bit for bit. A full copy takes 12 bytes per parameter, a step 0.92.">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./dsc-core-dark.svg">
  <img src="./dsc-core-light.svg" width="880" alt="The usual trainer runs the prompt again for each of 8 answers: 18,432 positions, 3.38 GiB. DSC Core runs the shared prompt once: 4,096 positions, 1.76 GiB, with the same SGD update.">
</picture>

## More results

- **Training checkpoints:** smaller than the published results of ULPack on all six rows of its own benchmark.
- **Scientific data:** ERA5 weather fields 36-39 % smaller than with the best pcodec settings.
- **Numeric tables:** the Silesia star catalogue 5.6 % smaller than with OpenZL trained on that file.

## Approach

- **Exact.** Compressed data is restored bit for bit, and every benchmark checks it.
- **Compared fairly.** Results are measured against the strongest available tools. Each repository gives the data, the
  hardware and the cases where another tool is better.
- **Portable.** The mlcodec file format is frozen and tested on x86 and ARM.

## Education

- **MSc, Computer Science:** Data Science and Machine Learning
- **MSc, Applied Statistics**
- **BSc, Statistics and Operations Research**

## Licensing

dsc-core is open source under Apache-2.0, and ffmpeg-dcx under GPL-2.0-or-later or a commercial licence. mlcodec and
mlcodec-replay are free for noncommercial use. For commercial licences, open an issue in the project's repository.

<sub>Code is written with AI coding assistants under my direction.</sub>
