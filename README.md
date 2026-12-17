# Sofia Budman — lossless codecs

Four codecs that give back every bit they were handed: one for video, one for audio, one for machine-learning
weights, and a small one for depth. Each was measured against the strongest tool of its field, and each card below
says where it wins and where it loses.

GitHub: [sofffik](https://github.com/sofffik)

## The through-line: borrow a trick from the next field over

Most of this work is one habit applied again and again: notice a technique that works in one kind of data, and ask
whether it works in another. Some transfers paid off, some did not; both are recorded.

| seen in | tried on | what happened |
|---|---|---|
| **video** — code a frame as its change from the previous frame | **training checkpoints** — code a checkpoint as its change from the previous one ("checkpoints are like video") | smaller than ULPack, the strongest published checkpoint coder, on all six rows of its own benchmark. The motion-style models carried over from video gave under 1 %: the reference transferred, the motion did not. |
| **her own block-copy coder** (BlockLZ) | **token-id streams** in mlcodec's integer coder | 9.4-11.8 bits a token without it, 2.74-5.09 with it. Still 2-6 % behind xz -9e. |
| **her method for reverse-engineering an unknown binary layout** | **quantised model files with undocumented block types** | three custom ternary formats of one model family decoded and repacked from each other: that repository went from 61.5 % to 33.9 % of its size. |
| **still images** (JPEG XL) — probability tables fixed per image | **video decoding speed** | dcxv's bitstream 3 decodes 6.8-14.4x faster than its bitstream 2 on Intel, for about 0.5-1 % more size. |
| **scientific archives** — floats that were really whole numbers times a step | **any float table** | a star catalogue 5.6 % smaller than Meta's OpenZL trained on that very file; weather fields 36-39 % smaller than the best pcodec setting. |

---

## dcxv — lossless video

**Why it exists.** Lossless video is what film masters, archives and scientific footage need, and the usual answer
(x264 or FFV1 in lossless mode) leaves 5-13 % on the table.

**How it works.** Every 16x16 block is predicted either from pixels already decoded in the same frame or from the
previous frame shifted by a half-pixel motion vector; what the prediction misses goes to an adaptive entropy coder.
Bitstream 3 keeps those decisions but lays the residuals out so that eight picture rows decode together in one
vector register (AVX2 on x86, NEON on ARM), with probability tables fixed per frame.

**Measured** — 14 clips (5 Xiph 8-bit, 9 AOM 10-bit), 1080p, 60 frames, three GitHub servers, every decode
bit-exact; totals on an Intel Xeon 6975P, 8-bit / 10-bit:

| against | their file is bigger by | encoding CPU time | decoding, one thread |
|---|---|---|---|
| x264 lossless, veryslow | 4.8 % / 7.0 % | dcxv needs 4.5-6.2x less | dcxv bitstream 3: 51-53 frames/s; x264 6-10 |
| x265 lossless | 11.3 % / 9.5 % | dcxv needs 4.1-5.3x less | x265 9-10 frames/s |
| FFV1 | 13.4 % / 9.5 % | **FFV1 needs 2-3x less** | FFV1 8-9 frames/s |
| x264 lossless, ultrafast | 24.1 % / 26.8 % | **x264 needs 8-10x less** | x264 35-37 frames/s: dcxv faster on 14 of 14 clips on Intel, 9 of 14 on AMD, 10 of 14 on an ARM Neoverse-N2 |

Also against AV1 (libaom, SVT) and VP9 lossless: 9.6-16.6 % and 13.0 % bigger than dcxv (10 clips, 8 frames each,
measured on a laptop).

**Where it loses.** FFV1 and x264's fast presets encode faster. On ARM the NEON decoder is measured on one core only
(Neoverse-N2), where x264 ultrafast still decodes faster on 4 of 14 clips; on Apple silicon the default is the scalar
decoder, because the NEON one has never run there. Bitstream 3 costs +0.5 % (60 frames) to +1 % (whole clips) against
bitstream 2. On noisy camera footage dcxv is already within 1-2.5 % of the measured noise floor, so no lossless coder
has much left to find there.

Repository: [ffmpeg-dcx](https://github.com/sofffik/ffmpeg-dcx) — a patch for FFmpeg 7.1, a C library and Python bindings.

---

## dcxa — lossless audio

**Why it exists.** FLAC is everywhere and fast but not small; the smallest coders are slow. dcxa asks how small a
plain adaptive predictor can get, and is at its best on separated stems — drums, bass, vocals — where tracks repeat
themselves.

**How it works.** A linear predictor guesses each sample from the ones before it, and is re-learned every 64 samples
from audio the decoder already has, so no coefficients are stored. A short adaptive filter refines the guess, stereo
goes as mid/side, and an optional repeat stage finds the earlier bar a loop is copying.

**Measured** — 16 songs of MUSDB18-HQ and their 64 stems, every coder run as a whole process with file I/O on one
GitHub server (Intel Xeon Platinum 8573C), 0 mismatches in 1,536 decodes:

| against | songs: their file is | stems: their file is (dcxa `-repeat 1`) | decoding speed, x real time |
|---|---|---|---|
| FLAC 1.5.0 `-8` | 2.97 % bigger | 9.5 % bigger | 760x (dcxa 167x) |
| WavPack 5.9.0 `-hh` | 1.52 % bigger | 10.6 % bigger | 477x |
| Monkey's Audio extra high | **0.77 % smaller** | 6.3 % bigger | 161x |

**Where it loses.** On finished songs Monkey's Audio extra high is smaller, at the same decoding speed. FLAC and
WavPack's default mode decode 4.5-5x faster. The repeat stage encodes at only 10x real time. OptimFROG and TAK were not measured.

Repository: [ffmpeg-dcx](https://github.com/sofffik/ffmpeg-dcx) (`-c:a dcxa`).

---

## mlcodec — model weights, checkpoints, quantised repositories

**Why it exists.** Training writes nearly the same model hundreds of times; model hubs keep thousands of fine-tunes
that are mostly their base; a GGUF repository stores ten quantisations of one set of weights. General compressors see
bytes, not numbers, and never notice.

**How it works.** It reads tensors as numbers and codes each one against the closest file it already has: the previous
checkpoint, the base model, the original float weights. For quantised GGUF files it re-runs the quantiser itself —
including the exact floating-point quirks of the uploader's compiler — and stores only the bytes that differ.
Everything decodes bit for bit; the format is frozen as version 1 and tested on four platforms.

**Measured** (GitHub servers unless noted; every round trip exact):

| case | mlcodec | best other, same data |
|---|---|---|
| consecutive training checkpoints, the six rows of ULPack's own benchmark | 0.5504 / 0.5126 / 0.3221 / 0.4095 / 0.7820 / 0.5994 of raw | ULPack as published 0.5705 / 0.5267 / 0.3255 / 0.4167 / 0.7920 / 0.6012; ULPack re-implemented and run on the same machine: smaller than us on 1 of 6 rows, and our decoder is 2.6-3.1x faster |
| a fine-tune stored against its base (bfloat16) | 44.9-45.8 % | ZipNN 54.4-54.9 % |
| one model file on its own | level with ZipNN (65.1-66.4 % against 65.5-66.6 % for bfloat16) | Hugging Face's own Xet storage: 84.5-86.8 % |
| 11 public GGUF repositories, 109 GB | 14.6 % of raw | Xet 81.3 % |
| GGUF repositories when the original weights and importance matrix are available | 0.03-0.15 % of raw (882 files byte-identical) | ggufpacker needs the float file inside: 9.5-11.3 % |
| an exact checkpoint after every optimizer step | about 1.1 bytes per parameter | 6.4-7.1 for a plain difference |

**Where it loses.** One file on its own is a tie with ZipNN, and ZipNN often decodes faster. With the float file kept
inside the archive, ggufpacker (published 2026-07, which first had the "store a recipe, not the quant" idea) is about
1 point smaller than mlcodec's frozen format on its own showcase repository. Lossless activations and KV caches stop
near 1.5x for every coder tried.

Repository: [mlcodec](https://github.com/sofffik/mlcodec). On PyPI: `pip install mlcodec` (a source distribution; pip
compiles the C libraries).

---

## Hidden whole numbers — a feature of mlcodec

**Why it exists.** Many float tables were never measured as floats: a star catalogue typed in as whole units of
0.001 s, a weather field packed as `offset + n x step` and later unpacked, a telescope image that is detector counts
times a calibration. A float compressor pays 20-40 bits a value for digits that carry no information.

**How it works.** The smallest gaps between sorted values are small multiples of the hidden step; a least-squares fit
finds it, widening only as far as its error cannot flip a rounding. The whole numbers are stored, and every float is
rebuilt bit for bit.

| data | mlcodec | best other, same data |
|---|---|---|
| Silesia `sao`, the star catalogue Meta uses to show OpenZL | 2,085,613 bytes | OpenZL trained on this very file: 2,210,422 (5.6 % bigger); decoding: mlcodec faster on 4 of 4 x86 servers by 3-15 %, level on ARM |
| ERA5 weather reanalysis, 720 fields | 5.6-5.8 bits a value | the best pcodec setting per field: 8.7-9.5 bits |
| SDSS survey images, 11 frames | 4.64 bits a pixel | the archive itself 8.92; pcodec 10.45 |

Where floats hide no whole numbers, mlcodec is level with pcodec and OpenZL, and pcodec decodes 3-4x faster.

**Upstream.** The same effect shows up in pcodec, an established numeric codec: reported to its maintainer
([pcodec#435](https://github.com/pcodec/pcodec/issues/435)); a fix is in preparation.

---

## dcx — float depth, in the same FFmpeg build

A lossless codec for 32-bit float depth frames, real time. Against known formats on 20 private depth frames (not
public, so not reproducible here): OpenEXR files 2.5-3.7x bigger, TIFF float + zstd 15 % bigger, JPEG-XL at its
slowest setting 0.8 % bigger at 6.4 s a frame.

---

## Reading the numbers

Every number comes with its competitor, its data and its machine. Laptop measurements are marked as such. Where a
reader cannot reproduce a result (private data, a benchmark that runs only on the author's server jobs), it says so.
Results that were found to be wrong were corrected, and the old claims are not repeated here.

Code written with AI coding assistants under the author's direction.
