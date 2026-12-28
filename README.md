# PLI Labs — Proprietary Legal Intelligence

Your proprietary work product is your proprietary intelligence.

**Nick Mermiges, Esq.** is a trial lawyer in Columbia, South Carolina, with more than eleven years of civil litigation, trials and appeals, and the founder of Proprietary Legal Intelligence. He runs his own litigation practice on AI every day and helps small and mid-sized civil litigation firms find where their work backs up and fix it. PLI Labs publishes the open research from that work: everything here was built first inside a working trial practice, on hardware he owns.

[Website](https://proprietarylegal.ai) · [Claude workflows](https://proprietarylegal.ai/frontier.html) · [Local models](https://proprietarylegal.ai/local.html) · [V100 builds](https://proprietarylegal.com/v100-builds.html) · [Blog](https://proprietarylegal.github.io/volta-v100-research/posts/) · [PLI Labs](https://proprietarylegal.ai/labs.html) · [Research](https://proprietarylegal.ai/research/index.html) · [Hugging Face](https://huggingface.co/ProprietaryLegal) · [Contact](https://proprietarylegal.ai/contact.html)

**In the press:** Tom's Hardware, November 9, 2026, by Shane Downing, on the eight-V100 build: [Lawyer builds private AI server with eight used Nvidia V100 GPUs — up to 215 tokens per second to keep legal files offline, costing about $2,400 per four-GPU board](https://www.tomshardware.com/tech-industry/artificial-intelligence/lawyer-builds-private-ai-server-with-eight-used-nvidia-v100-gpus-up-to-215-tokens-per-second-to-keep-legal-files-offline-costing-about-usd2-400-per-four-gpu-board).

## The builds

Each of our seven V100 builds for DeepSeek, Inkling, Muse Glimmer, NemoChonk and Qwen4 includes the server, installation instructions, measured speeds, test conditions and limits. Read the summaries of the DeepSeek and Inkling builds on our website at [V100 builds](https://proprietarylegal.com/v100-builds.html).

### [Muse Glimmer 1.5 30B V100 Mega Speed Honeypot](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Muse-Glimmer-1.5-30B-NVFP4-1-to-8x32GB)

Meta's Muse Glimmer 1.5 30B in Meta's own 4-bit weights on one, two, four or eight V100s of 32 GB. One card is enough: it writes one chat at 106 tokens a second, two cards at 196, four at 329. Four cards write 16 chats together at 1,270 tokens a second, eight at 1,990. Four read a new prompt at up to 4,880 tokens a second; eight read one together at up to 7,960. Text, pictures and tool calls. The engine is 1CatAI's 1CatRT with changes of ours. One script checks the cards, builds the engine, fetches the model and starts it. Release of 2026-12-28.
[Install the server](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Muse-Glimmer-1.5-30B-NVFP4-1-to-8x32GB/blob/main/RUNNING.md) · [What we changed](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Muse-Glimmer-1.5-30B-NVFP4-1-to-8x32GB/blob/main/docs/kernels.md) · [Measurements and conditions](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Muse-Glimmer-1.5-30B-NVFP4-1-to-8x32GB#measurements)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Muse-Glimmer-1.5-30B-NVFP4-1-to-8x32GB/main/docs/img/reading-dark.svg">
  <img alt="Tokens a second reading a new prompt on one, two, four and eight cards" src="https://raw.githubusercontent.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Muse-Glimmer-1.5-30B-NVFP4-1-to-8x32GB/main/docs/img/reading-light.svg" width="880">
</picture>

### [V100 Mega Speed Honeypot V-4: Qwen4-35B-A3B on four 16 GB cards](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-Qwen4-35B-A3B-NVFP4-4x16GB)

Qwen4-35B-A3B, a mixture-of-experts model, for four cards of 16 GB, with or without NVLink. Without NVLink the layers are split over the cards: it reads a new prompt at up to 9,750 tokens a second and writes prose, law and code at 186 to 251 in one chat, text only. With NVLink every card works on every layer: it reads at up to 16,700, writes 428 to 541 and takes pictures. We measured on 32 GB cards held to 16 GB and have not run it on real 16 GB cards. The engine is 1CatAI's 1CatRT with changes of ours. One script checks the cards, builds the engine, fetches the model and starts it. Release of 2026-12-27.
[Install the server](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-Qwen4-35B-A3B-NVFP4-4x16GB/blob/main/RUNNING.md) · [What we changed](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-Qwen4-35B-A3B-NVFP4-4x16GB/blob/main/docs/kernels.md) · [Measurements and conditions](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-Qwen4-35B-A3B-NVFP4-4x16GB#measurements)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-Qwen4-35B-A3B-NVFP4-4x16GB/main/docs/img/reading-dark.svg">
  <img alt="Tokens a second reading a new prompt, with and without NVLink, for this build and for 1CatRT v2.1.0 on the same four cards" src="https://raw.githubusercontent.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-Qwen4-35B-A3B-NVFP4-4x16GB/main/docs/img/reading-light.svg" width="880">
</picture>

### [V100 Mega Speed Honeypot V-4: NemoChonk-Nano 95B on four cards](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-NemoChonk-Nano-95B-A7B-MXFP4-4x32GB-TP4)

NemoChonk-Nano 95B, Mistral's mixture-of-experts model, on one board of four cards in Mistral's own 4-bit weights. It reads a new prompt at up to 15,300 tokens a second, writes 270 to 380 in one chat and 1,550 across 24 chats. The engine is 1CatAI's 1CatRT with 18 kernels of ours. One script checks the cards, builds the engine, fetches the model and starts it. Release of 2026-12-27.
[Install the server](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-NemoChonk-Nano-95B-A7B-MXFP4-4x32GB-TP4/blob/main/RUNNING.md) · [What we changed](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-NemoChonk-Nano-95B-A7B-MXFP4-4x32GB-TP4/blob/main/docs/kernels.md) · [Measurements and conditions](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-NemoChonk-Nano-95B-A7B-MXFP4-4x32GB-TP4#measurements)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-NemoChonk-Nano-95B-A7B-MXFP4-4x32GB-TP4/main/docs/img/reading-dark.svg">
  <img alt="Tokens a second reading a new prompt, by its length, for this build and for 1CatRT v2.1.0 on the same four cards" src="https://raw.githubusercontent.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-NemoChonk-Nano-95B-A7B-MXFP4-4x32GB-TP4/main/docs/img/reading-light.svg" width="880">
</picture>

### [V100 Mega Speed Honeypot V-12: Inkling 2 Small on twelve cards](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4)

We serve text on twelve 32 GB V100s in three NVLink groups. In three trials on December 26, 2026, the server began answering after 11.56 seconds on average for a new 128,000-token prompt. Adding 877 tokens to an existing chat of that size took 0.279 seconds on average. We measured both times before repairing a timing fault that could stop the server. See the [measurements and hardware settings](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4#measurements).

[Model files and download status](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4) · [How we built it](https://proprietarylegal.github.io/volta-v100-research/posts/inkling-2-small.html) · [Install the server](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4/blob/main/RUNNING.md) · [Kernel guide](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4/blob/main/LLM-README.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4/main/docs/img/speed-dark.svg">
  <img alt="Inkling writing speed on code and legal text by opening length, and seconds to the first token for a new prompt" src="https://raw.githubusercontent.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4/main/docs/img/speed-light.svg" width="880">
</picture>

### [V100 Mega Speed Honeypot V-12: DeepSeek V4.1 Flash on twelve cards](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4)

[![V100 Mega Speed Honeypot V-12, DeepSeek V4.1 Flash on twelve V100s: at 128K it reads 14,577 tokens a second, writes 340 on code in one chat and 752 in three, and begins to answer a next turn after 0.40 seconds](https://raw.githubusercontent.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4/main/docs/img/banner.png)](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4)

DeepSeek-V4.1-Flash-1214 with every routed expert in NVFP4 on twelve cards, three pipeline stages of four,
eight slots, chats of up to 524K tokens. At 128K on December 28, one chat read its prompt at 14,577 tokens/s and wrote 340.2 for code and 191.4 for prose. The first token arrived in 9.0 seconds. Eight cards ran at a 185 W limit and four at 200 W.
[Model files on Hugging Face](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4) · [How we built it](https://proprietarylegal.github.io/volta-v100-research/posts/volta-12x-amplify.html)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4/main/docs/img/speed-1214-change-dark.svg">
  <img alt="Reading and writing speed of one chat by prompt length, before and after the release of 2026-12-28" src="https://raw.githubusercontent.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4/main/docs/img/speed-1214-change-light.svg" width="880">
</picture>

[![At 128K, three chats wrote 752 tokens/s of code and 437 of prose. Four wrote 602 and 297.](assets/volta-12x-amplify.svg)](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4)

### [V100 Mega Speed Honeypot V-8: DeepSeek V4.1 Flash on eight cards](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4)

[![V100 Mega Speed Honeypot V-8, DeepSeek V4.1 Flash on eight V100s: at 128K it reads 11,457 tokens a second, writes 240 in one chat and 343 in three, and begins to answer a next turn after 0.33 seconds](https://raw.githubusercontent.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/main/docs/img/banner.png)](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4)

DeepSeek-V4.1-Flash-1214 on eight cards, two pipeline stages of four, four slots, chats of up to 524K tokens. A quantization of our own: 7,449 of the 15,360 routed experts in the model's own 4-bit form, the others in EXL3 at 2.4 bits, most of them encoded by us. It picks the same next token as the full model at
95.2 % of the positions (mean of six kinds of public text). Release of 2026-12-26. [Model card on Hugging Face](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4) · [How we built it](https://proprietarylegal.github.io/volta-v100-research/posts/volta-8x-amplify.html)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/main/docs/img/speed-dark.svg">
  <img alt="Seconds to the first token by prompt length, and writing speed" src="https://raw.githubusercontent.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/main/docs/img/speed-light.svg" width="880">
</picture>

### [V100 Mega Speed Honeypot V-4: DeepSeek V4.1 Flash on four cards](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4)

[![V100 Mega Speed Honeypot V-4, DeepSeek V4.1 Flash on four V100s: it reads a 128K prompt at 6,804 tokens a second, writes 133 on code after a short prompt, holds three chats of 523K tokens and begins to answer a short question after 0.33 seconds](https://raw.githubusercontent.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4/main/docs/img/banner.png)](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4)

DeepSeek-V4.1-Flash-1214 on one board of four cards, with no expert left out and none quantized further: all 15,360 lie in the machine's memory in the model's own 4-bit form, two fifths of them on the cards as well, and the processor computes
those that a round of writing misses. Three slots, chats of up to 524K tokens. Release of 2026-12-26.
[Hugging Face](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4) · [How we built it](https://proprietarylegal.github.io/volta-v100-research/posts/volta-4x-amplify.html)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4/main/docs/img/speed-dark.svg">
  <img alt="Tokens a second of one chat: writing by kind of text, writing and reading by length of the prompt" src="https://raw.githubusercontent.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4/main/docs/img/speed-light.svg" width="880">
</picture>

### [Mega Speed Honeypot](https://github.com/ProprietaryLegal/MegaSpeed-Honeypot-DeepSeek-V4.1-Flash-1214-EXL3-2xDGX-Spark-TP2)

DeepSeek-V4.1-Flash-1214 on two DGX Sparks: our patches, settings and scripts on top of MiaAI-Lab's recipe and TensorFold.

### [Swift 1.5 on four V100s](https://github.com/ProprietaryLegal/swift-1.5-v100)

UkisAI's 27B model on one board of four cards, with an unmodified engine release: the easiest way to try a V100 board.

## Earlier builds, superseded, kept as a record

They served DeepSeek-V4.1-Flash-1017. Their repositories alone do not make a running server.

### [Volta Max uPLIft](https://github.com/ProprietaryLegal/Volta-Max-uPLIft-FP4-DeepSeek-V4.1-Flash-1017-NVFP4-8xV100-SXM2-PP2xTP4)

As much of the routed work at NVIDIA's NVFP4 precision as fits on eight cards, every expert on the cards.

[![Volta Max uPLIft: 8x V100-SXM2-32GB; at 128K context: decode 148 tok/s on code, 146 on JSON, 79 on legal text, 77 on prose; prefill 2,727 to 3,145 tok/s, first token after 43.8 s; three requests together 176 tok/s, same tokens as each alone; KV cache: 524K tokens of context per request, two slots, a follow-up resumes in 0.69 s](assets/volta-max-uplift.svg)](https://github.com/ProprietaryLegal/Volta-Max-uPLIft-FP4-DeepSeek-V4.1-Flash-1017-NVFP4-8xV100-SXM2-PP2xTP4)

### [Volta sPLIt](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/tree/volta-split-1017)

The whole 249 GB model resident on eight 2018 cards.

[![Volta sPLIt: 8x V100-SXM2-32GB; at 128K context: decode 183 tok/s on code, 197 on JSON, 111 on legal text, 91 on prose; prefill 2,200 tok/s, first token after 59 s; one request at a time; KV cache: 524K tokens of context per request](assets/volta-split.svg)](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/tree/volta-split-1017)

### [Volta Full NVFP4](https://github.com/ProprietaryLegal/Volta-Full-NVFP4-DeepSeek-V4.1-Flash-8xV100)

Every routed expert at exactly NVFP4 precision on eight cards, the less-used ones served from host RAM.

[![Volta Full NVFP4: 8x V100-SXM2-32GB plus host RAM; decode 28 to 30 tok/s on legal-style text; prefill 1,419 to 1,595 tok/s, a 498K-token prompt read in 326.6 s; one request at a time; KV pool 2.08M tokens, 524K context per request](assets/volta-full-nvfp4.svg)](https://github.com/ProprietaryLegal/Volta-Full-NVFP4-DeepSeek-V4.1-Flash-8xV100)

### [DGX sPLIce](https://github.com/ProprietaryLegal/DGX-sPLIce-DeepSeek-V4.1-Flash-2xDGX-Spark-2xRTX3090-drafter-x86-offload)

Two DGX Sparks serve the model; an x86 machine holds the Engram tables in RAM over RDMA and runs the drafter on two RTX 3090s.

[![DGX sPLIce: 2x DGX Spark, 2x RTX 3090 and one x86 host; at 128K context: decode 62 tok/s on prose for one stream, prefill 2,650 tok/s; four streams 322 tok/s on JSON, 192 on code; KV pool 1.93M tokens, 327,680 tokens of context per request](assets/dgx-splice.svg)](https://github.com/ProprietaryLegal/DGX-sPLIce-DeepSeek-V4.1-Flash-2xDGX-Spark-2xRTX3090-drafter-x86-offload)

## The research

### [Volta V100 research](https://proprietarylegal.github.io/volta-v100-research/)

The long read and the source research behind the Volta builds: the card's architecture, every optimization build
by build (with the ones that lost), the test method, kernel building for sm_70, and a
[hardware list with links](https://proprietarylegal.github.io/volta-v100-research/hardware.html) for building your
own boards. [Repository](https://github.com/ProprietaryLegal/volta-v100-research).

### [Blog](https://proprietarylegal.github.io/volta-v100-research/posts/)

One post a build: the problem that had to be solved, what won, what lost, and the speeds.

## The skill

### [PLI Volta Builder](https://github.com/ProprietaryLegal/pli-volta-builder)

An agent skill for Claude Code and Codex that puts a large language model on old NVIDIA cards and makes it fast: what
fits, the first launch, tests that catch a wrong answer, kernels for the card, a staged campaign with many builders at
once, one honest bench, and the pages for GitHub and Hugging Face. Every tool has a test that needs no card. Install
with `./install.sh --both`.

### [PLI Custom Quant](https://github.com/ProprietaryLegal/pli-custom-quant)

When a model and the chats you need will not fit together, this companion to Volta Builder helps you decide which
weights to keep and which to shrink. Measure the cards, fit the experts or dense matrices, then check the pack
against the original on fresh text. One skill for Claude Code and Codex, with a complete example on a processor.

## More

Components, earlier builds and mirrors of upstream work are under
[all repositories](https://github.com/ProprietaryLegal?tab=repositories).

PLI Labs is the open research arm of Proprietary Legal Intelligence. We publish methods, code and measured results
so you can inspect the work before hiring us. For AI systems on approved frontier APIs, private cloud or hardware
you own, [reach us through the contact page](https://proprietarylegal.ai/contact.html).

Proprietary Legal Intelligence LLC is a technology consultancy, not a law firm, and does not provide legal services or legal advice.
