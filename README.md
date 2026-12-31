<a href="#user-content-on-our-own-engine"><img alt="PLI Labs. Big models on old cards. The Megaspeed Honeypots are here." src="assets/top.png" width="100%"></a>

# PLI Labs — Proprietary Legal Intelligence

Your proprietary work product is your proprietary intelligence.

**Nick Mermiges, Esq.** is a trial lawyer in Columbia, South Carolina, with more than eleven years of civil litigation, trials and appeals, and the founder of Proprietary Legal Intelligence. He runs his own litigation practice on AI every day and helps small and mid-sized civil litigation firms find practical, productivity enhancing AI solutions, piece by piece, that are tailored to the practice and its professionals. Most of that consulting is about putting frontier LLMs to work in law firms.

**PLI Labs** is his side project: building local hardware, running local models on it and optimizing their speed and performance. It overlaps with the consulting, because a local model is one specific solution that works for some firms. It began as a hobby and has become a niche expertise. Everything here was built on hardware he owns.

[Website](https://proprietarylegal.ai) · [Claude workflows](https://proprietarylegal.ai/frontier.html) · [Local models](https://proprietarylegal.ai/local.html) · [V100 builds](https://proprietarylegal.com/v100-builds.html) · [Blog](https://proprietarylegal.github.io/volta-v100-research/posts/) · [PLI Labs](https://proprietarylegal.ai/labs.html) · [Research](https://proprietarylegal.ai/research/index.html) · [Hugging Face](https://huggingface.co/ProprietaryLegal) · [Contact](https://proprietarylegal.ai/contact.html)

**In the press:** Tom's Hardware, November 9, 2026, by Shane Downing, on the eight-V100 build: [Lawyer builds private AI server with eight used Nvidia V100 GPUs — up to 215 tokens per second to keep legal files offline, costing about $2,400 per four-GPU board](https://www.tomshardware.com/tech-industry/artificial-intelligence/lawyer-builds-private-ai-server-with-eight-used-nvidia-v100-gpus-up-to-215-tokens-per-second-to-keep-legal-files-offline-costing-about-usd2-400-per-four-gpu-board).

**On this page**

- **[On our own engine](#user-content-on-our-own-engine):** [DeepSeek on twelve V100s](#user-content-v100-megaspeed-honeypot-v-12-deepseek-v41-flash) · [DeepSeek on eight V100s and memory](#user-content-v100-megaspeed-honeypot-v-8-fp-deepseek-v41-flash) · [Muse Glimmer on one, two or four](#user-content-v100-megaspeed-honeypot-v-1-to-v-4-muse-glimmer-15) · [the engine itself](#user-content-v100-megaspeed-honeypot-engine)
- **[More Megaspeed Honeypots](#user-content-more-megaspeed-honeypots):** [Qwen4 on four of 16 GB](#user-content-v100-megaspeed-honeypot-v-4-qwen4-35b) · [DeepSeek on eight V100s](#user-content-v100-megaspeed-honeypot-v-8-deepseek-v41-flash) · [on four](#user-content-v100-megaspeed-honeypot-v-4-deepseek-v41-flash) · [Mistral 5 Nano on four V100s](#user-content-v100-megaspeed-honeypot-v-4-mistral-5-nano) · [DeepSeek on two DGX Sparks](#user-content-dgx-megaspeed-honeypot-deepseek-v41-flash) · [Inkling 2 Small on twelve](#user-content-v100-megaspeed-honeypot-v-12-inkling-2-small)
- **[Research and tools](#user-content-research-and-tools):** [Volta V100 research](#user-content-volta-v100-research) · [Blog](#user-content-blog) · [PLI Volta Builder](#user-content-pli-volta-builder) · [PLI Custom Quant](#user-content-pli-custom-quant) · [V100 memory clock](#user-content-v100-memory-clock) · [Swift 1.5 on four V100s](#user-content-swift-15-on-four-v100s)
- **[Earlier builds](#user-content-earlier-builds)** · **[More](#user-content-more)**

## On our own engine

The Megaspeed Honeypots are servers for large models on hardware anyone can buy used. The number is the number of cards: V-4 runs on four Tesla V100s, V-12 on twelve. DeepSeek on eight or twelve cards and Muse Glimmer on one, two or four run on the [V100 Megaspeed Honeypot engine](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine), our own, written in Rust and CUDA. Each repository has the code, the scripts that install it, and the conditions of each test. Texts, lengths and settings differ, so the figures are not a ranking.

### [V100 Megaspeed Honeypot V-12: DeepSeek V4.1 Flash](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4)

<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4"><img alt="V100 Megaspeed Honeypot V-12: DeepSeek V4.1 Flash on twelve V100s: at 128K it reads 15,239 tokens a second, writes 360 on code in one chat and 916 in three, and begins to answer the next turn after 0.35 seconds" src="assets/deepseek-v12-wide.png" width="100%"></a>

DeepSeek V4.1 Flash with all 15,360 experts in DeepSeek's own 4-bit form in the memory of twelve cards, eight chats at once. On public tests it solves 98.2% of HumanEval, 97.0% of MATH-500 and 96.2% of GSM8K.<br>
[Install](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4#run-it) · [Measurements](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4#speed) · [Converted weights for the 1Cat-vLLM package](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4) · [How we built the first version](https://proprietarylegal.github.io/volta-v100-research/posts/volta-12x-amplify.html)

### [V100 Megaspeed Honeypot V-8 FP: DeepSeek V4.1 Flash](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-FP-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-8x32GB-PP2xTP4)

<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-FP-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-8x32GB-PP2xTP4"><img alt="V100 Megaspeed Honeypot V-8 FP: DeepSeek V4.1 Flash on eight V100s and the computer's memory: at 128K it reads 7,464 tokens a second, writes 214 on code in one chat and 342 in two, and begins to answer the next turn after 1.02 seconds" src="assets/deepseek-v8-fp-wide.png" width="100%"></a>

DeepSeek V4.1 Flash with all 15,360 experts in DeepSeek's own 4-bit form on eight cards. The computer's memory holds them all, and the cards keep the 11,185 that are asked for most. It solves 98.2% of HumanEval.<br>
[Install](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-FP-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-8x32GB-PP2xTP4#run-it) · [Measurements](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-FP-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-8x32GB-PP2xTP4#speed)

### [V100 Megaspeed Honeypot V-1 to V-4: Muse Glimmer 1.5](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-1-to-V-4-Muse-Glimmer-1.5-30B-NVFP4-1-to-4x32GB)

<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-1-to-V-4-Muse-Glimmer-1.5-30B-NVFP4-1-to-4x32GB"><img alt="V100 Megaspeed Honeypot V-1 to V-4: Muse Glimmer 1.5 30B on one, two or four V100s: four cards read a 30K prompt at 4,612 tokens a second, write 399 on code and begin to answer the next turn after 0.26 seconds" src="assets/muse-v1-v4-wide.png" width="100%"></a>

Muse Glimmer 1.5 30B on one, two or four cards: text, pictures, tools and structured output. We rounded Meta's 16-bit original to 4 bits ourselves; word by word it stays 37% closer to the original than Meta's own 4-bit release.<br>
[Install](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-1-to-V-4-Muse-Glimmer-1.5-30B-NVFP4-1-to-4x32GB#run-it) · [Measurements](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-1-to-V-4-Muse-Glimmer-1.5-30B-NVFP4-1-to-4x32GB#speed) · [Our weights](https://huggingface.co/ProprietaryLegal/Muse-Glimmer-1.5-30B-Megaspeed-Honeypot-NVFP4) · [In 16 and 8 bits](https://huggingface.co/ProprietaryLegal/Muse-Glimmer-1.5-30B-Megaspeed-Honeypot-BF16-INT8)

### [V100 Megaspeed Honeypot engine](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine)

<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine"><img alt="V100 Megaspeed Honeypot engine: one engine for all our models. One chat, writing code: DeepSeek V4.1 Flash at 446 tokens a second on twelve V100s and at 214 on eight with memory, Muse Glimmer 1.5 at 399 on four and at 123 on one" src="assets/engine-wide.png" width="100%"></a>

One program in Rust serves them all, without Python. New in version 4.1: DeepSeek on eight cards with every expert at 4 bits, our own weights for Muse, and pictures for DeepSeek on twelve cards when you ask for them. DeepSeek on four cards, Qwen4 and Mistral 5 Nano answer on it as well; we are still working on their speed.<br>
[Install](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine#run-it) · [Measurements](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine#how-fast) · [Version 4.1.1](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine/releases/tag/v4.1.1) · [How it is built](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine/blob/main/docs/DESIGN.md)

## More Megaspeed Honeypots

The V-8 and V-4 packages for DeepSeek run on 1CatAI's [1Cat-vLLM](https://github.com/1CatAI/1CatRT/tree/release/v1.6) with our kernels and changes; Mistral and Qwen4 run on its successor [1CatRT](https://github.com/1CatAI/1CatRT), and the two DGX Sparks on [TensorFold](https://github.com/ashhart/TensorFold). Inkling runs on an earlier engine of ours.

### [V100 Megaspeed Honeypot V-4: Qwen4 35B](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-Qwen4-35B-A3B-NVFP4-4x16GB)

<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-Qwen4-35B-A3B-NVFP4-4x16GB"><img alt="V100 Megaspeed Honeypot V-4: Qwen4 35B on four V100s of 16 GB: with NVLink it reads a 115K prompt at 16,660 tokens a second, writes 541 on code and begins to answer the next turn after 0.15 seconds" src="assets/qwen4-v4-wide.png" width="100%"></a>

Qwen4 35B for four cards of 16 GB. The speeds shown are with NVLink; without it the server reads up to 9,746 tokens a second and writes code at 251. Measured on 32 GB cards held to 16 GB. A user has run it on four real 16 GB cards.<br>
[Install](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-Qwen4-35B-A3B-NVFP4-4x16GB/blob/main/RUNNING.md) · [Measurements](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-Qwen4-35B-A3B-NVFP4-4x16GB#measurements) · [Our weights](https://huggingface.co/ProprietaryLegal/Qwen4-35B-A3B-Megaspeed-Honeypot-NVFP4) · [What we changed](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-Qwen4-35B-A3B-NVFP4-4x16GB/blob/main/docs/kernels.md)

### [V100 Megaspeed Honeypot V-8: DeepSeek V4.1 Flash](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4)

<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4"><img alt="V100 Megaspeed Honeypot V-8: DeepSeek V4.1 Flash on eight V100s: at 128K it reads 11,457 tokens a second, writes 319 on code in one chat and 598 in three, and begins to answer the next turn after 0.33 seconds" src="assets/deepseek-v8-wide.png" width="100%"></a>

DeepSeek V4.1 Flash on eight cards, in a quantization of our own: 7,449 experts as DeepSeek made them, 7,911 in EXL3 at 2.4 bits on average.<br>
[Install](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/blob/main/RUNNING.md) · [Measurements](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4#speed) · [Model files](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4) · [How we built it](https://proprietarylegal.github.io/volta-v100-research/posts/volta-8x-amplify.html)

### [V100 Megaspeed Honeypot V-4: DeepSeek V4.1 Flash](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4)

<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4"><img alt="V100 Megaspeed Honeypot V-4: DeepSeek V4.1 Flash on four V100s: it reads a 128K prompt at 6,804 tokens a second, writes 133 on code after a short prompt and begins to answer a short question after 0.33 seconds" src="assets/deepseek-v4-wide.png" width="100%"></a>

DeepSeek V4.1 Flash on one board of four. The computer's memory holds every expert in DeepSeek's own 4-bit form; the cards hold two fifths of them as well.<br>
[Install](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4/blob/main/RUNNING.md) · [Measurements](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4#speed) · [Model files](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4) · [How we built it](https://proprietarylegal.github.io/volta-v100-research/posts/volta-4x-amplify.html)

### [V100 Megaspeed Honeypot V-4: Mistral 5 Nano](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-NemoChonk-Nano-95B-A7B-MXFP4-4x32GB-TP4)

<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-NemoChonk-Nano-95B-A7B-MXFP4-4x32GB-TP4"><img alt="V100 Megaspeed Honeypot V-4: Mistral 5 Nano (NemoChonk 95B) on four V100s: it reads a 15K prompt at 15,271 tokens a second, writes 324 on code in one chat and 1,583 in 24, and begins to answer the next turn after 0.13 seconds" src="assets/nemochonk-v4-wide.png" width="100%"></a>

Mistral 5 Nano (NemoChonk 95B) in Mistral's own 4-bit weights on one board of four.<br>
[Install](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-NemoChonk-Nano-95B-A7B-MXFP4-4x32GB-TP4/blob/main/RUNNING.md) · [Measurements](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-NemoChonk-Nano-95B-A7B-MXFP4-4x32GB-TP4#measurements) · [What we changed](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-NemoChonk-Nano-95B-A7B-MXFP4-4x32GB-TP4/blob/main/docs/kernels.md)

### [DGX Megaspeed Honeypot: DeepSeek V4.1 Flash](https://github.com/ProprietaryLegal/DGX-MegaSpeed-Honeypot-DeepSeek-V4.1-Flash-1214-EXL3-2xDGX-Spark-TP2)

<a href="https://github.com/ProprietaryLegal/DGX-MegaSpeed-Honeypot-DeepSeek-V4.1-Flash-1214-EXL3-2xDGX-Spark-TP2"><img alt="DGX Megaspeed Honeypot: DeepSeek V4.1 Flash on two DGX Sparks: it reads a 128K prompt at 5,561 tokens a second, writes 98 on code in one chat and 179.5 in eight" src="assets/deepseek-dgx-wide.png" width="100%"></a>

DeepSeek V4.1 Flash on two DGX Sparks with our patches to MiaAI-Lab's recipe and TensorFold. SparkModelBench measured 98.4 tokens a second writing code. The eight-chat figure includes reading and waiting.<br>
[Install](https://github.com/ProprietaryLegal/DGX-MegaSpeed-Honeypot-DeepSeek-V4.1-Flash-1214-EXL3-2xDGX-Spark-TP2#building-and-running) · [Measurements](https://github.com/ProprietaryLegal/DGX-MegaSpeed-Honeypot-DeepSeek-V4.1-Flash-1214-EXL3-2xDGX-Spark-TP2#speed) · [Model files](https://huggingface.co/ProprietaryLegal/DGX-MegaSpeed-Honeypot-DeepSeek-V4.1-Flash-1214-EXL3-2xDGX-Spark-TP2)

### [V100 Megaspeed Honeypot V-12: Inkling 2 Small](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4)

<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4"><img alt="V100 Megaspeed Honeypot V-12: Inkling 2 Small on twelve V100s: at 128K it reads 11,070 tokens a second, writes 383 on code in one chat and 788 in four, and begins to answer the next turn after 0.28 seconds" src="assets/inkling-v12-wide.png" width="100%"></a>

Inkling 2 Small on twelve cards. The engine, kernels and text server are our own. We measured reading and one chat on December 26, before we repaired a fault that could stop the server. On December 29, after both repairs to the drafter, four chats at 127,642 tokens wrote code at 788.5 tokens a second together.<br>
[Install](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4/blob/main/RUNNING.md) · [Measurements](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4#measurements) · [Model files](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4) · [How we built it](https://proprietarylegal.github.io/volta-v100-research/posts/inkling-2-small.html)

## Research and tools

### [Volta V100 research](https://proprietarylegal.github.io/volta-v100-research/)

<a href="https://proprietarylegal.github.io/volta-v100-research/"><img alt="Volta V100 research: every win and every loss" src="assets/research.png" width="100%"></a>

What the card can do, every optimization build by build, and how to write and test kernels for it.<br>
[Read it](https://proprietarylegal.github.io/volta-v100-research/) · [Hardware list](https://proprietarylegal.github.io/volta-v100-research/hardware.html) · [Repository](https://github.com/ProprietaryLegal/volta-v100-research)

### [Blog](https://proprietarylegal.github.io/volta-v100-research/posts/)

<a href="https://proprietarylegal.github.io/volta-v100-research/posts/"><img alt="Blog: what won and what lost" src="assets/blog.png" width="100%"></a>

One post a build: the problem that had to be solved, what won, what lost, and the speeds.<br>
[Read it](https://proprietarylegal.github.io/volta-v100-research/posts/)

### [PLI Volta Builder](https://github.com/ProprietaryLegal/pli-volta-builder)

<a href="https://github.com/ProprietaryLegal/pli-volta-builder"><img alt="PLI Volta Builder: new models on old cards" src="assets/builder.png" width="100%"></a>

An agent skill for Claude Code and Codex that puts a large model on old NVIDIA cards and makes it fast. Install with <code>./install.sh --both</code>.<br>
[Repository](https://github.com/ProprietaryLegal/pli-volta-builder)

### [PLI Custom Quant](https://github.com/ProprietaryLegal/pli-custom-quant)

<a href="https://github.com/ProprietaryLegal/pli-custom-quant"><img alt="PLI Custom Quant: make the model fit" src="assets/quant.png" width="100%"></a>

When the model and your chats do not fit together: which weights to keep, which to shrink, and a check against the original.<br>
[Repository](https://github.com/ProprietaryLegal/pli-custom-quant)

### [V100 memory clock](https://github.com/ProprietaryLegal/v100-memory-clock)

<a href="https://github.com/ProprietaryLegal/v100-memory-clock"><img alt="V100 memory clock: 1,053 instead of 877.5 MHz" src="assets/memory-clock.png" width="100%"></a>

Raises the memory clock of a V100 in steps and tests each one. One of our twelve cards failed above stock. This version of the program has not run on a card yet.<br>
[Repository](https://github.com/ProprietaryLegal/v100-memory-clock) · [Results](https://github.com/ProprietaryLegal/v100-memory-clock/blob/main/RESULTS.md)

### [Swift 1.5 on four V100s](https://github.com/ProprietaryLegal/swift-1.5-v100)

<a href="https://github.com/ProprietaryLegal/swift-1.5-v100"><img alt="Swift 1.5 on four V100s: the easy first build" src="assets/swift.png" width="100%"></a>

UkisAI's 27B model with an unmodified engine release: the easiest way to try a V100 board.<br>
[Repository](https://github.com/ProprietaryLegal/swift-1.5-v100) · [Model card](https://huggingface.co/ProprietaryLegal/swift-1.5-27b-v100-serving)

## Earlier builds

The four builds below served DeepSeek-V4.1-Flash-1017. Their repositories alone do not make a running server. We also keep the [July DeepSeek V4 Flash recipe](https://github.com/ProprietaryLegal/deepseek-v4-flash-v100) for llama.cpp.

<details>
<summary><b>Show them</b></summary>

### [Volta Max uPLIft](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-FP-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-8x32GB-PP2xTP4/tree/volta-max-uplift-1017)

<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-FP-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-8x32GB-PP2xTP4/tree/volta-max-uplift-1017"><img alt="Volta Max uPLIft: superseded by V-8 FP" src="assets/max-uplift.png" width="100%"></a>

As much of the routed work at NVIDIA's NVFP4 precision as fits on eight cards, every expert on the cards.

### [Volta sPLIt](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/tree/volta-split-1017)

<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/tree/volta-split-1017"><img alt="Volta sPLIt: superseded by V-8" src="assets/split.png" width="100%"></a>

A 249 GB model with every expert in the memory of eight cards from 2018. Its Engram tables stay in the computer's memory.

### [Volta Full NVFP4](https://github.com/ProprietaryLegal/Volta-Full-NVFP4-DeepSeek-V4.1-Flash-8xV100)

<a href="https://github.com/ProprietaryLegal/Volta-Full-NVFP4-DeepSeek-V4.1-Flash-8xV100"><img alt="Volta Full NVFP4: superseded by V-8" src="assets/full-nvfp4.png" width="100%"></a>

Every routed expert at exactly NVFP4 precision on eight cards, the less-used ones served from host RAM.

### [DGX sPLIce](https://github.com/ProprietaryLegal/DGX-sPLIce-DeepSeek-V4.1-Flash-2xDGX-Spark-2xRTX3090-drafter-x86-offload)

<a href="https://github.com/ProprietaryLegal/DGX-sPLIce-DeepSeek-V4.1-Flash-2xDGX-Spark-2xRTX3090-drafter-x86-offload"><img alt="DGX sPLIce: superseded by the DGX Megaspeed Honeypot" src="assets/dgx-splice.png" width="100%"></a>

Two DGX Sparks serve the model; an x86 machine holds the Engram tables in RAM over RDMA and runs the drafter on two RTX 3090s.

</details>

## More

Components, earlier builds and mirrors of upstream work are under
[all repositories](https://github.com/ProprietaryLegal?tab=repositories).

PLI Labs is the open research arm of Proprietary Legal Intelligence. We publish methods, code and measured results
so you can inspect the work before hiring us. For AI systems on approved frontier APIs, private cloud or hardware
you own, [reach us through the contact page](https://proprietarylegal.ai/contact.html).

Proprietary Legal Intelligence LLC is a technology consultancy, not a law firm, and does not provide legal services or legal advice.
