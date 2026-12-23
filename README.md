# Sofia

**I design and build data and AI systems, from the mathematics to the working product.**  25 years in DATA END TO END . I am also a
mother of four.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./idea-dark.svg">
  <img src="./idea-light.svg" width="880" alt="The common idea of the projects: predict what is already known and keep only the difference. Prediction plus difference gives the original data, bit for bit. mlcodec predicts from the base model or the previous checkpoint, mlcodec-replay from the optimizer arithmetic, ffmpeg-dcx from the previous frame, earlier samples and nearby values; dsc-core computes a shared prompt once.">
</picture>

## What I work on

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./models-dark.svg">
  <img src="./models-light.svg" width="880" alt="Four small animations of kinds of models: a line fitted to noisy data, the shortest route through points, points sorted into groups, and a neural network whose error falls during training.">
</picture>

- **Video and games:** quality and fraud checks for recorded gameplay, time alignment of recordings from several players, and
  a web game engine whose sessions become datasets with exact depth and labels.
- **Neural networks:** research on a video world model that follows the player's actions; a 124M-parameter language model
  trained from scratch on a laptop GPU.
- **Data platforms:** warehouses, metric definitions, and an AI analyst whose answers are checked by code before anyone sees them.
- **AI agents:** triage of security alerts, where language models may raise an alarm but never close one; teams of coding agents.
- **Mathematics and signals:** exact laws hidden in numeric data, the sign problem of quantum chemistry, faults in spacecraft
  telemetry, statistical earthquake prediction.
- **Business models:** fraud, segmentation, recommendations, churn and lifetime value.
- **Compression and training:** the open projects below.

## Projects

| Project | Purpose | Key result |
|---|---|---|
| [**mlcodec**](https://github.com/sofffik/mlcodec) | Lossless compression of model weights, checkpoints, fine-tunes and GGUF repositories | 109 GB of public GGUF repositories reduced to **14.6 %**, given the original float weights; Hugging Face Xet: 81.3 %. BLOOM-176B checkpoints saved 1,000 steps apart: **32 %** |
| [**mlcodec-replay**](https://github.com/sofffik/mlcodec-replay) | Bit-exact rollback to any step of a PyTorch training run | **0.92 bytes** per parameter for each BF16 step, against 12 for a full checkpoint |
| [**dsc-core**](https://github.com/sofffik/dsc-core) | GRPO and full fine-tuning of language models on small GPUs | **1.9 times less** GPU memory for a GRPO step than the usual trainer with the same SGD update: 1.76 against 3.38 GiB |
| [**ffmpeg-dcx**](https://github.com/sofffik/ffmpeg-dcx) | Lossless video, audio and float depth codecs for FFmpeg | Video **4-6 % smaller** than x264 in its slowest lossless preset, on 14 clips in 1080p |

`pip install mlcodec`

The repositories whose names end in `-runner` only run automated benchmarks.

## Video and audio codecs

### Video: dcxv

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./video-codec-dark.svg">
  <img src="./video-codec-light.svg" width="880" alt="Lossless video codec dcxv: every block of a frame is predicted from its own frame or from a shifted block of the previous frame. Only the difference is stored, and the decoder gets the same frame back bit for bit. x264 in its slowest lossless preset needs 5.8 percent more space on 14 clips.">
</picture>

A film changes little from one frame to the next. dcxv finds where every block of the picture was in the previous frame, or
predicts it from its own frame, and stores only the difference. The decoder repeats the prediction and gets the same video back,
bit for bit.

- **Size:** files 4-6 % smaller than with x264 in its slowest lossless preset, on 14 clips in 1080p.
- **Speed:** on one thread of an Intel server it decodes faster than x264 in its fastest lossless preset on all 14 clips, on AMD on 9
  of 14. That x264 preset and FFV1 encode faster.

### Audio: dcxa

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./audio-codec-dark.svg">
  <img src="./audio-codec-light.svg" width="880" alt="Lossless audio codec dcxa: adaptive filters learn from the samples already heard and predict the next one, and one channel helps to predict the other. Only the small error is stored; the decoder repeats the same learning. On 16 songs FLAC needs 3 percent and WavPack 1.5 percent more space; Monkey's Audio 0.8 percent less.">
</picture>

dcxa learns to predict the next sample from the sound it has already decoded, and learns again every 64 samples. One stereo channel
helps to predict the other. Only the error is stored. The decoder repeats the same learning, so the file needs no
description of the predictor.

- **Size:** smaller than FLAC and WavPack on all 16 test songs. Monkey's Audio is 0.8 % smaller.
- **Speed:** the learning costs time, and FLAC decodes 4.5 times faster.

## How they work

### mlcodec

**1. GGUF repositories.** A repository often holds many quantised versions of one model. mlcodec starts from the original float
weights, repeats the quantisation of llama.cpp and stores only what differs. Every file is rebuilt bit for bit; the original
weights are needed for that.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./mlcodec-dark.svg">
  <img src="./mlcodec-light.svg" width="880" alt="A GGUF repository holds many quantised versions of one model. mlcodec starts from the original float weights, repeats the quantisation of llama.cpp and stores only what differs, so every file is rebuilt bit for bit. 11 public repositories, 109 GB: 14.6 percent of the original size with mlcodec, 81.3 percent with Hugging Face Xet.">
</picture>

**2. Training checkpoints.** Training saves the whole model again and again, although it changes little between two saves.
mlcodec treats checkpoints like the frames of a film: the first is kept in full, and each next one is stored as its difference
from the one before. The weights and the optimizer state come back bit for bit.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./checkpoints-dark.svg">
  <img src="./checkpoints-light.svg" width="880" alt="Training saves the whole model again at every checkpoint. mlcodec keeps the first checkpoint in full and stores each next one as a small difference from the one before, and every checkpoint is restored bit for bit. BLOOM-176B checkpoints 1,000 steps apart: 32.2 percent of the original size with mlcodec, 44.8 percent with ZipNN.">
</picture>

- **Weights:** 32-78 % of the original size, depending on the model and on the steps between saves. This is smaller than the
  published results of ULPack, the strongest published method I found, on all six rows of its own table.
- **Full training checkpoint with AdamW state:** 29.5 % when saved after every step, 35.6 % after 10 steps, 41.5 % after 100
  (Pythia-70m).
- To open a checkpoint you need the one it was stored against.

### mlcodec-replay

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./replay-dark.svg">
  <img src="./replay-light.svg" width="880" alt="mlcodec-replay keeps one full copy and a small file for every training step. To go back to step 5 it starts from the full copy and repeats steps 1 to 5; the result is the same bit for bit. A full copy takes 12 bytes per parameter, a step 0.92.">
</picture>

**Example with mlcodec-replay.** This is a real run. The learning rate is set 100 times too high after step 110 and the training
breaks. Replay goes back to step 100, where the weights and the optimizer are the same bit for bit, and a new branch trains on.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./go-back-dark.svg">
  <img src="./go-back-light.svg" width="880" alt="Animation of a real run in four steps: train as usual with run.record(); after step 110 training breaks; run.restore(100) goes back; run.branch trains on with the old learning rate.">
</picture>

### dsc-core

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./dsc-core-dark.svg">
  <img src="./dsc-core-light.svg" width="880" alt="The usual trainer runs the prompt again for each of 8 answers: 18,432 positions, 3.38 GiB. DSC Core runs the shared prompt once: 4,096 positions, 1.76 GiB, with the same SGD update.">
</picture>

## More results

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
