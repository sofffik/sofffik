# Sofia

**I design and build data and AI systems, from the mathematics to the working product.** 25 years in data, end to end. I am also a mother of four.

**Open projects:** [mlcodec](#user-content-mlcodec) · [mlcodec-gguf](#user-content-mlcodec-gguf) · [mlcodec-versions](#user-content-mlcodec-versions) · [textkv](#user-content-textkv) · [mlcodec-replay](#user-content-mlcodec-replay) · [mlcodec-robotics](#user-content-mlcodec-robotics) · [mlcodec-auto](#user-content-mlcodec-auto) · [dsc-core](#user-content-dsc-core) · [ffmpeg-dcx](#user-content-codecs)

## What I build

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./products-dark.svg">
  <img src="./products-light.svg" width="880" alt="Five products on shared layers. Products: a data and AI platform, security operations AI, game recording intelligence, game worlds for AI, codecs and training tools. Layers: delivery through BI dashboards, chat and Claude, case reports, APIs and packages; control by guards, test sets, quality checks and people; intelligence from LLM agents, RAG, machine learning, neural networks, signal processing and statistics; meaning in a semantic layer, a knowledge base and labels; data in pipelines, a data lake and a warehouse; and the sources. The animation lights the layers that each product uses.">
</picture>

Five products, each built through all the layers, from raw data to the people who use it.

## BI and data engineering

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./data-dark.svg">
  <img src="./data-light.svg" width="880" alt="From raw data to a decision: product events, payments, advertising, devices and medical data go through checked pipelines into a warehouse and a data lake. Metrics and models are built on top, and people decide with dashboards, forecasts and experiments.">
</picture>

- **Warehouses and data lakes from zero.** Data models, ETL and ELT, governance and access: Snowflake, BigQuery, Redshift, SQL
  Server, Oracle, Spark, AWS and Azure.
- **Reporting that people use.** KPI systems and dashboards for management, marketing, product, finance and investors: Tableau,
  Power BI, Looker and my own applications.
- **Product and marketing analytics.** User journeys, retention, cohorts, attribution, cost of a user, return on spend and
  game economies.
- **Experiments and statistics.** Design of experiments, monitoring of A/B tests, Bayesian, survival, multivariate and
  nonparametric methods, time series and stochastic processes.
- **Leadership.** Roadmaps, hiring, teams of 4-8 people across countries, and results explained to executives and investors.

## How I think

I look for the right question before the answer, and often borrow a structure from another field.

- **Judge a video without watching it.** The encoder has already done the analysis: it spends few bytes on a frozen or repeated
  picture. So the size of each compressed frame is a measurement.
- **Treat two players as two sound recordings.** Their network traffic can be compared like two signals, with a separate threshold
  for every game.
- **Refuse an impossible result.** A model said that the player's input hardly affects the picture. In a video game that cannot be
  true, so I checked the data: the actions were out of step with the video.
- **See a checkpoint as a video frame.** Each version of a neural network differs a little from the one before, so it can be stored
  like the next frame of a film.
- **Use structure where instructions fail.** A language model kept changing its answer with the wording of the question. Now code
  chooses the metric and the period, and the model explains.
- **Price the two errors differently.** A false alarm costs minutes, a missed attack can cost the company. So AI may raise an
  alert and never close it.
- **Measure the limit first.** The noise floor of a video shows how far any lossless codec can go, before one is built.

## The products in detail

### Recorded gameplay: quality, anti-cheat, players and actions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./recordings-dark.svg">
  <img src="./recordings-light.svg" width="880" alt="Illustration: signals of one recorded game session on one time axis. The checks mark frozen video, scripted mouse movement and typing in chat, give the pressed keys names of game actions, and recognise a person by the way of playing. Below, the events of two players from the same match are shifted until they lie on one clock.">
</picture>

An engine and a service that judge a recorded game session from video, mouse, keyboard, gamepad, game events and network
traffic together, and compare every game with its own clean recordings.

- **Video as a signal.** Frozen, looped and copied video is found with signal processing on the sizes of the compressed frames,
  without decoding the pictures.
- **Input as a signal.** Scripts, macros and mouse jigglers give themselves away by rhythm, smoothness and repetition. Mouse and
  gamepad have separate checks. Idle time, a broken logger and an empty delivery are three different verdicts.
- **A fingerprint for every person.** People differ in how they move the mouse and hold the keys. I study this as a way to
  recognise the same person in a new recording and to find shared accounts.
- **A barcode for every session.** All channels of a session become one picture, so a repeated or empty session shows at once.
- **Who played together.** Players of one match are found among separate recordings, from game events first and network traffic
  second. The network traffic of two players is compared like two recordings of one sound.
- **Synchronisation.** Players are placed on one clock from clock readings, game events, network, input, sound, loading screens
  and on-screen timers, and the result is checked against a signal that was not used for it.
- **Chat from keystrokes.** Typed messages are told apart from gameplay by how long the keys are held.
- **Meaning of input, game by game.** Keys and mouse become named actions through a vocabulary and rules for each game. When the
  input alone cannot decide between two actions, the result says so.

### Data and AI platform

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./data-platform-dark.svg">
  <img src="./data-platform-light.svg" width="880" alt="Data and AI platform. The top layer uses the data: eight dashboards (daily report, revenue, product, user activity, desktop app, installs, marketing, data quality), analytics of payback, lifetime value, channels and attribution, and AI agents and reports: an analyst, a strategist, an ad analyst, findings, a spend report and a weekly digest. Claude works with a plugin of 19 skills, a company sign-in and two MCP servers: one for data, one for marketing. The data server asks for the platform if it is not named, uses an agreed formula or an SQL agent, hides personal data, saves each answer and compares the numbers in the reply with the data. A question from the chat, Claude or a dashboard passes four caches and a router. A known metric is answered by one of 31 approved formulas without a language model. An open question goes to agents: memory, an analyst that investigates with tools, an SQL agent and a strategist. Protection against made-up numbers checks the query with 13 rules, then the answer: impossible values, every number traced to the data, weak advice held back. The answer shows its source, trust level and known problems. Below is the semantic layer with metrics, joins, business rules, data faults, rulings and checked SQL; proven corrections approved by a person fill it. Under it are sources, a data lake and a warehouse. Control: 126 questions with known answers and 10 new ones every week, alerts from the data, cost control with a daily budget for each user and a model chosen by task, and seven agents every night.">
</picture>

A complete product for a company's data: sources, data lake, warehouse, semantic layer, analytics, BI, and language model agents on
top. People use it in dashboards, in reports and alerts, in a chat, and inside Claude.

- **Semantic layer.** Metrics, tables, joins, business rules and known faults of the data are written down for the machine. The
  same question in different words leads to one definition and one number.
- **RAG over the company's own knowledge.** Before an agent writes a query, it looks up metric definitions, table diagrams, join
  rules and SQL examples that were checked before.
- **Analytics.** Cohorts, lifetime value, payback, attribution, the real effect of a marketing channel, and unusual values.
- **Routing.** A small model recognises the kind of question. Known metrics are answered from their definition without a language
  model writing SQL; open questions go to an agent that investigates step by step; strategic questions are split into several
  lines of analysis.
- **Checks before the answer.** A guard stops queries that would give a believable but wrong number, such as a join that counts
  revenue many times. Advice to spend money is held back when it rests on numbers that cannot be right.
- **Quality layers.** Agents check the data, the definitions, the dashboards and the analyst every day or every week: complete
  data, agreement between sources, the same metric on every page, test questions with known answers. Another check looks for
  false alarms.
- **Marketing economics.** Spend is followed from the campaign to the account, then to lifetime value, return and payback by
  cohort.
- **Inside Claude.** A server and a plugin give Claude the same definitions, checks and dashboards that the application uses.
- **Cost.** Four levels of cache, a daily budget for each user and a choice of model by task.

### Security operations AI

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./security-dark.svg">
  <img src="./security-light.svg" width="880" alt="Security operations AI. Processes, Windows events, network, sign-ins and files arrive as alerts, are brought to one format and routed to one of 42 playbook topics. Four engines examine each alert at the same time: eight blocklists of attacker addresses, hostile networks, Tor exits and malware hosts, with allowlists of trusted vendors, known services and cloud networks; behaviour checks with weights; the history of the account, computer and address; and a gradient boosting model with 20 features that separates false alarms, harmless events and attacks. Decision rules weigh the findings. They close a case only when there is no clear sign of an attack, the alert type is safe and the same account is not active elsewhere. Unsure cases go to local language agents: a script reviewer, a playbook worker with tools, three idea agents, retrieval of similar cases, five analyst agents who vote, a chief agent and a one-way valve. The models can raise a case but never close it. A clear attack is escalated by the rules at once. Agents reach the data through one interface of 12 tools described in one format. Each customer has its own process, and each case ends with a full record. Analytics show risk over time, attack stages, how often each alert type is a real attack, errors by type, missing data and a quality gate for each change.">
</picture>

A product for security teams, now a working prototype: it takes in alerts, investigates them with rules, machine learning, RAG and
a panel of language models, and hands a person a finished case that says what could not be checked.

- **Knowledge.** More than 250 public playbooks brought into one format and merged by topic, with their decision rules and
  descriptions of false alarms. Rules produce findings for and against an attack, each with a weight.
- **History.** Cases are joined by account, computer and address into a timeline. Several quiet alerts about one account can
  matter more than one loud alert.
- **Machine learning.** A gradient boosting model estimates whether an alert is real and passes on the reasons. It is
  tested only on cases it has not seen.
- **A panel of language models.** Several security models read the findings and similar past cases, ask for missing data and vote;
  a reasoning model writes the conclusion.
- **A one-way valve.** Code accepts only answers that cite a real check, and never lets the panel close an alert. Text hidden in
  an alert therefore cannot talk the panel into closing it.
- **Errors by type.** Missed attacks are counted separately from false alarms, because an average hides them.

### Games that produce datasets

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./engine-dark.svg">
  <img src="./engine-light.svg" width="880" alt="Illustration: one frame of a game session, replayed exactly and drawn four times: the picture, the depth, the objects with their labels, and the motion between frames.">
</picture>

A browser game engine for co-op games with one to four players: flying, boats and night racing. Because the engine is my own, every
label is known exactly and nothing has to be estimated from the video.

- **Exact replay.** The simulation runs in fixed steps with its own mathematics and random numbers. A session is stored as input,
  and a replay must reach the same state at every step.
- **Every layer of the picture.** Colour, depth, surface directions, objects, materials, motion of every pixel and camera, together with
  input, events and network. Each layer, its precision and frame rate can be switched on or off.
- **Checks from geometry.** Motion is followed there and back and compared with depth and camera. Planted errors prove that
  every check works. A frame with one unlabelled pixel is refused.
- **Play over the network.** Rooms, reconnection, and computer players that a person can replace during the game.
- **Test players with characters.** A beginner, a player who drives into walls, one who does nothing. They find faults that
  ordinary test bots miss.
- **Built by a team of AI agents** under rules I set: the one who builds never approves, and progress is counted from evidence.

## Codecs

### Video: dcxv

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./video-codec-dark.svg">
  <img src="./video-codec-light.svg" width="880" alt="Lossless video codec dcxv: every block of a frame is predicted from its own frame or from a shifted block of the previous frame. Only the difference is stored, and the decoder gets the same frame back bit for bit. On 14 clips FFV1 with a long GOP needs 5.2 percent more space, and x264 in its slowest lossless preset 5.9 percent more.">
</picture>

A film changes little from one frame to the next. dcxv finds where every block of the picture was in the previous frame, or
predicts it from its own frame, and stores only the difference. The decoder repeats the prediction and gets the same video back,
bit for bit.

- **Size:** on 14 clips in 1080p, the files of FFV1 with a long GOP are 5.2 % bigger, and those of x264 in its slowest lossless preset 5.9 %.
  FFV1 is slightly smaller on one of the clips.
- **Speed:** it decodes 4-9 times faster than FFV1 and about as fast as the fastest lossless preset of x264, or faster. That preset and FFV1 encode
  faster.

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

### Depth and single frames: dcx

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./dcx-dark.svg">
  <img src="./dcx-light.svg" width="880" alt="The dcx codec works on every frame alone. A value is predicted from its neighbours that are already decoded. For each frame the encoder tries three predictors, the middle of the neighbours, a plane through them, and the left value, and takes the best one. Only the error is stored, and the frame comes back bit for bit.">
</picture>

The second codec for pictures. dcx was built for 32-bit float depth maps and also takes 8-bit colour video. Every frame is coded
alone, so any frame opens without the others. The encoder tries three ways to predict a value from its neighbours and keeps the
best one for each frame. For ordinary video, dcxv gives smaller files, because it also uses the previous frames.

### Codecs for AI models and robots

| Codec | What it makes smaller |
|---|---|
| [**mlcodec**](#user-content-mlcodec) | Model weights and training checkpoints |
| [**mlcodec-gguf**](#user-content-mlcodec-gguf) | Many rounded versions (GGUF) of one model |
| [**mlcodec-versions**](#user-content-mlcodec-versions) | Many fine-tunes of one model on one GPU |
| [**textkv**](#user-content-textkv) | The KV cache of long texts, 64 times (lossy) |
| [**mlcodec-replay**](#user-content-mlcodec-replay) | Every step of a training run |
| [**mlcodec-robotics**](#user-content-mlcodec-robotics) | Robot datasets; SmolVLA trains faster |

Each name leads to its description and animation on this page.

## Models and research

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./models-dark.svg">
  <img src="./models-light.svg" width="880" alt="Four small animations of kinds of models: a line fitted to noisy data, the shortest route through points, points sorted into groups, and a neural network whose error falls during training. An illustration, not measured data.">
</picture>

- **Recommendation systems** for content feeds, music catalogues and games, with A/B tests against lists made by editors.
- **Anomaly and fraud detection** in online banking, product metrics, recorded gameplay and
  spacecraft telemetry: 0.909 on the light channel set of Mission 2 of the ESA benchmark, second of 12 methods (best 0.949).
- **Health data.** I led machine learning in digital health: recommendations, anomaly detection, language processing, clustering, churn
  and models for clinical research.
- **Business models.** Lifetime value, churn, survival, segmentation, forecasting and A/B testing.
- **Mathematics and signals.** Exact laws hidden in numeric data, the sign problem of quantum chemistry, pitch detection in music,
  statistical earthquake prediction.

### World model for a game

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./world-dark.svg">
  <img src="./world-light.svg" width="880" alt="World model: from the past frames and the input of the player one network marks where the picture will change, a diffusion model draws what appears there, and both give the next frame. An illustration, not measured data.">
</picture>

A model that learns a game from recordings and draws its next frames. It reads not only the picture and the keys but also
named actions, sound and the second player.

- One network decides where the picture will change, and a diffusion model draws what appears there.
- Best results so far: sharp single frames, and moving parts predicted better than by repeating the last frame. With a real frame
  put back every few steps, the generated video scored better than a still picture.
- I replaced the average error, which rewards blurred pictures, with a score of motion, edges and structure, checked by eye.
- Open: long sequences without real frames, and a stronger response to the player.

**Related models:** mouse and keys recovered from video alone, tested on players the network had never seen; labels for game
surfaces transferred from photographs; a language model with 124M parameters trained from scratch on a laptop GPU.

## Open projects

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./idea-dark.svg">
  <img src="./idea-light.svg" width="880" alt="The common idea of the projects: predict what is already known and keep only the difference. Prediction plus difference gives the original data, bit for bit. mlcodec predicts from the base model or the previous checkpoint, mlcodec-replay from the optimizer arithmetic, ffmpeg-dcx from the previous frame, earlier samples and nearby values; dsc-core computes a shared prompt once.">
</picture>

| Project | Purpose | Key result |
|---|---|---|
| [**mlcodec**](https://github.com/sofffik/mlcodec) | Lossless compression of model weights, checkpoints, fine-tunes and GGUF repositories | 109 GB of public GGUF repositories reduced to **14.6 %**, given the original float weights; Hugging Face Xet: 81.3 %. BLOOM-176B checkpoints saved 1,000 steps apart: **32 %** |
| [**mlcodec-gguf**](https://github.com/sofffik/mlcodec-gguf) | Many rounded versions (GGUF) of one language model kept as one small recipe, and a check of where a downloaded file comes from | With the original weights and importance matrix: 7 repositories of 6.5-25.3 GB stored in **0.03-0.15 %** of their size |
| [**mlcodec-versions**](https://github.com/sofffik/mlcodec-versions) | Many fine-tunes of one model on one GPU, switched in place, bit for bit | Four fine-tunes of SmolLM2-360M in **0.45 GB** instead of 2.89 GB, beside the live model; a switch takes 9-13 ms on an NVIDIA L4 |
| [**textkv**](https://github.com/sofffik/textkv) | The KV cache of a long text in a small file, so that the model does not read the text again (lossy) | **64 times smaller**: 27.9 MB instead of 1.79 GB for 31,000 tokens on Qwen2.5-7B; LongBench 60.2 instead of 60.4 |
| [**mlcodec-replay**](https://github.com/sofffik/mlcodec-replay) | Bit-exact rollback to any step of a PyTorch training run | **0.92 bytes** per parameter for each BF16 step, against 12 for a full checkpoint |
| [**mlcodec-robotics**](https://github.com/sofffik/mlcodec-robotics) | Faster SmolVLA training in LeRobot, and lossless storage of robot datasets | A training step in **0.35 s** instead of 1.91 s on an NVIDIA L4, batch 64, with 5.4 instead of 14.4 GB of GPU memory |
| [**mlcodec-auto**](https://github.com/sofffik/mlcodec-auto) | Finds the formulas that connect the columns of a table, from the numbers alone | **52 of 89** documented formulas named on 14 tables it had never seen; the published tools Virtual and TaCLe: 16 and 13. First unseen test: 31 of 118 |
| [**dsc-core**](https://github.com/sofffik/dsc-core) | GRPO and full fine-tuning of language models on small GPUs | **1.9 times less** GPU memory for a GRPO step than the usual trainer with the same SGD update: 1.76 against 3.38 GiB |
| [**ffmpeg-dcx**](https://github.com/sofffik/ffmpeg-dcx) | Lossless video, audio and float depth codecs for FFmpeg | Video files **5 % smaller** than FFV1 and 5-6 % smaller than x264 veryslow, on 14 clips in 1080p |

`pip install mlcodec` · `pip install mlcodec-gguf`

The repositories whose names end in `-runner` only run automated benchmarks.

## How they work

### mlcodec

**1. GGUF repositories.** A repository often holds many quantised versions of one model. mlcodec starts from the original float
weights, repeats the quantisation of llama.cpp and stores only what differs. Every file is rebuilt bit for bit; the original
weights are needed for that. The 14.6 % is the sum over 11 repositories, measured in three runs; single repositories
range from under 1 % to 79 %.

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

### mlcodec-gguf

To run a language model on a normal computer, people round its numbers, and the file gets several times smaller. One model is
usually published in many such versions. Files of this kind are called GGUF, and the versions have names such as `Q8_0`, `Q6_K` and `Q4_K_M`.
Together they often take tens of gigabytes.

All these versions were calculated from the same original model. So mlcodec-gguf does not keep the files. It repeats the calculation,
compares the result with the real file and keeps only a recipe: the settings and the numbers that came out differently. When you need a
file, it is calculated again, byte for byte the same.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./gguf-dark.svg">
  <img src="./gguf-light.svg" width="880" alt="The file Q4_K_M is a row of numbers. The same numbers are calculated again from the original model, and only two come out differently. The recipe keeps those two. To get the file back, the numbers are calculated again and the two are put in: the same file, byte for byte. Real example: two files of 1829.5 MB become a recipe of 4.0 MB. The original model is needed and not counted.">
</picture>

- **Who needs it:** people who keep or publish many versions of one model, or want to check whether a downloaded file was really made from the
  published model.
- **You need the original model** to get the files back. Its size is not counted in the numbers below.
- **Best case,** when you also have the importance matrix (a small file that some authors use for rounding): 0.03-0.15 % of the size on 7 whole repositories.
- **With the original model only:** 14.6 % together on 11 public repositories, 109 GB.
- **Without the original model:** 41-44 % for three versions of one model, measured on three models.

### mlcodec-versions

Several full fine-tunes of one model often do not fit on one card. mlcodec-versions keeps one live copy of the weights and stores
every fine-tune as its whole-number difference from the base. A switch takes the difference of A away and adds that of B in one
pass. Whole numbers do not round, so every bit is right.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./versions-dark.svg">
  <img src="./versions-light.svg" width="880" alt="Animation of one weight during a switch from fine-tune A to fine-tune B: 0x3c02 minus 2 gives the base, 0x3c00, and the base plus minus 1 gives 0x3bff, the weight of B. Four fine-tunes of SmolLM2-360M take 2.89 GB as full copies and 0.45 GB packed.">
</picture>

- **SmolLM2-360M, four fine-tunes:** 0.45 instead of 2.89 GB; a switch in 9-13 ms, against 59 ms for uploading a full copy when needed.
- **Qwen2.5-1.5B, four fine-tunes:** 4.58 instead of 12.35 GB; 48-57 ms against 250 ms.
- It saves memory and is not the fastest way to switch: a full copy uploaded ahead of time takes 6.2 and 26.8 ms.
- Models of 7B and more were not measured.

### textkv

Before a language model answers a question about a long text, it reads the text and builds notes for every word, the KV cache.
textkv predicts most of the cache from the text itself, by running the first layers of the model again, and stores only the
rounded difference.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./textkv-dark.svg">
  <img src="./textkv-light.svg" width="880" alt="Animation of textkv. Saving: the model reads the text once, the notes of the later layers are also predicted from the first layers, and only the difference is stored next to the text. Loading: the first layers run again, the prediction is repeated and the stored difference is added.">
</picture>

- **Size:** 27.9 MB instead of 1.79 GB for a text of 31,000 tokens on Qwen2.5-7B.
- **Quality at 64 times smaller:** LongBench 60.2 instead of 60.4, on 400 prompts, measured with the research code. At 128 times: 58.7.
- **Loading:** 7.3-9.1 times faster than reading the text again, for 11,700-31,200 tokens on an NVIDIA L4.
- It is lossy, and an early version: one model was measured at full size.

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

### mlcodec-robotics

SmolVLA is a model that controls a robot from camera pictures and a sentence. In its usual training the vision model is frozen, yet
it computes the same pictures again in every step. mlcodec-robotics computes them once and stores the result. It also packs robot
datasets without losing a bit, and training reads the packed folder directly.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./robotics-dark.svg">
  <img src="./robotics-light.svg" width="880" alt="Animation at measured speed. LeRobot decodes video and runs the vision model, the language model and the action expert in every SmolVLA training step: 1.91 seconds a step and 14.4 GB on the card. With stored features 0.35 seconds and 5.4 GB, with stored keys 0.23 seconds.">
</picture>

- **Training step:** 0.35 s instead of 1.91 s with the same printed losses; 0.23 s when the frozen language model is stored too, rounded
  to 2 bits. One run each on an NVIDIA L4 at batch 64; at batch 8 it is 1.5 times faster.
- **Numbers of a dataset** (joint angles, commands, forces): 0.6-80 % smaller than the best rival on 12 of 12 public sets.
- The trained policy was judged by its loss, not yet in a simulator or on a robot.
- Datasets of mp4 video hardly shrink, by 0.4 %.

### mlcodec-auto

A table often comes without a description: some of its columns were computed from others, and nobody wrote the formulas down.
mlcodec-auto finds such formulas from the numbers alone. A printed number is an interval (`43.1` means 43.05 to 43.15), and the
program asks which formulas can be exactly true within these intervals. Every formula must earn more evidence than the search
for it has cost.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./auto-dark.svg">
  <img src="./auto-light.svg" width="880" alt="Animation: mlcodec-auto tries formulas on the orbits of 892 asteroids. A straight line agrees with 149 rows, a square root with 10, and a = per_y^(2/3), Kepler's third law, with all 892.">
</picture>

- **Tables it had never seen:** 52 of 89 documented formulas named on 14 tables; the published tools Virtual and TaCLe named
  16 and 13. The first such test, before repairs, gave 31 of 118.
- **False formulas:** 7 in 6,361 random tables made to hold no exact formula, and 6 in 2,240 tables that an independent reviewer
  made to break it.
- On spreadsheets Auto-Relate, a tool made for them, reports more formulas found.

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

- **MSc, Computer Science:** Data Science and Machine Learning, Reichman University
- **MSc, Applied Statistics**, Tel Aviv University, distinction student
- **BSc, Statistics and Operations Research**, Tel Aviv University

## Licensing

dsc-core is open source under Apache-2.0, and ffmpeg-dcx under GPL-2.0-or-later or a commercial licence. mlcodec,
mlcodec-gguf, mlcodec-versions, mlcodec-replay, mlcodec-robotics, mlcodec-auto and textkv are free for noncommercial use. For commercial licences, open an issue in the project's repository.

<sub>Code is written with AI coding assistants under my direction.</sub>
