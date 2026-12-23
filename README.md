# Sofia

**Data and machine learning architect with a background in statistics.** I build lossless compression and memory-efficient
training tools for machine learning, video and audio. The tools are written in C, Python and CUDA.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./idea-dark.svg">
  <img src="./idea-light.svg" width="880" alt="The common idea of the projects: predict what is already known and keep only the difference. Prediction plus difference gives the original data, bit for bit. mlcodec predicts from the base model or the previous checkpoint, mlcodec-replay from the optimizer arithmetic, ffmpeg-dcx from the previous frame, earlier samples and nearby values; dsc-core computes a shared prompt once.">
</picture>

## Projects

| Project | Purpose | Key result |
|---|---|---|
| [**mlcodec**](https://github.com/sofffik/mlcodec) | Lossless compression of model weights, checkpoints, fine-tunes and GGUF repositories | 109 GB of public GGUF repositories reduced to **14.6 %**, given the original float weights; Hugging Face Xet: 81.3 % |
| [**mlcodec-replay**](https://github.com/sofffik/mlcodec-replay) | Bit-exact rollback to any step of a PyTorch training run | **0.92 bytes** per parameter for each BF16 step, against 12 for a full checkpoint |
| [**dsc-core**](https://github.com/sofffik/dsc-core) | GRPO and full fine-tuning of language models on small GPUs | A GRPO step in **1.79 GB**; separate sequences do not fit on the same 6 GB card |
| [**ffmpeg-dcx**](https://github.com/sofffik/ffmpeg-dcx) | Lossless video, audio and float depth codecs for FFmpeg | Video **9 % smaller** than FFV1, decoded 3-9 times faster |

`pip install mlcodec`

The repositories whose names end in `-runner` only run automated benchmarks.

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
