<a href="#the-megaspeed-honeypots"><img alt="PLI Labs. Big models on old cards. The Megaspeed Honeypots are here." src="assets/top.png" width="100%"></a>

# PLI Labs — Proprietary Legal Intelligence

Your proprietary work product is your proprietary intelligence.

**Nick Mermiges, Esq.** is a trial lawyer in Columbia, South Carolina, with more than eleven years of civil litigation, trials and appeals, and the founder of Proprietary Legal Intelligence. He runs his own litigation practice on AI every day and helps small and mid-sized civil litigation firms find where their work backs up and fix it. PLI Labs publishes the open research from that work: everything here was built first inside a working trial practice, on hardware he owns.

[Website](https://proprietarylegal.ai) · [Claude workflows](https://proprietarylegal.ai/frontier.html) · [Local models](https://proprietarylegal.ai/local.html) · [V100 builds](https://proprietarylegal.com/v100-builds.html) · [Blog](https://proprietarylegal.github.io/volta-v100-research/posts/) · [PLI Labs](https://proprietarylegal.ai/labs.html) · [Research](https://proprietarylegal.ai/research/index.html) · [Hugging Face](https://huggingface.co/ProprietaryLegal) · [Contact](https://proprietarylegal.ai/contact.html)

**In the press:** Tom's Hardware, November 9, 2026, by Shane Downing, on the eight-V100 build: [Lawyer builds private AI server with eight used Nvidia V100 GPUs — up to 215 tokens per second to keep legal files offline, costing about $2,400 per four-GPU board](https://www.tomshardware.com/tech-industry/artificial-intelligence/lawyer-builds-private-ai-server-with-eight-used-nvidia-v100-gpus-up-to-215-tokens-per-second-to-keep-legal-files-offline-costing-about-usd2-400-per-four-gpu-board).

## The engine

<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine"><img alt="V100 Megaspeed Honeypot engine: one engine for all our models. DeepSeek V4.1 Flash on twelve V100s: at 128K it reads 15,239 tokens a second, after an 8K prompt it writes 446 on code, and it begins to answer the next turn after 0.35 seconds" src="assets/engine.png" width="100%"></a>

**[V100 Megaspeed Honeypot engine](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine)** is our own serving engine for Tesla V100 cards, written in Rust and CUDA: one program for all our models. DeepSeek V4.1 Flash runs on it on twelve cards, Muse Glimmer 1.5 on one, two or four. The other models follow one by one.<br>
[Run it](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine#run-it) · [Measurements](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine#how-fast) · [How it is built](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine/blob/main/docs/DESIGN.md)

## The Megaspeed Honeypots

These servers run large models on hardware anyone can buy used, and on two DGX Sparks. The number is the number of cards: V-4 runs on four Tesla V100s, V-12 on twelve. DeepSeek on twelve cards runs on our own engine. The packages below for DeepSeek on eight and four cards use 1CatAI's [1Cat-vLLM](https://github.com/1CatAI/1Cat-vLLM); those for Mistral, Muse Glimmer and Qwen4 use its [1CatRT](https://github.com/1CatAI/1CatRT). Each repository has the code, the scripts that install it, and every speed with the conditions it was measured under. Texts, lengths and settings differ, so the figures are not a ranking.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4"><img alt="V100 Megaspeed Honeypot V-12: DeepSeek V4.1 Flash on twelve V100s: at 128K it reads 15,239 tokens a second, writes 360 on code and begins to answer the next turn after 0.35 seconds" src="assets/deepseek-v12.png" width="100%"></a>
<br><b><a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4">V100 Megaspeed Honeypot V-12</a></b><br>
DeepSeek V4.1 Flash with all 15,360 experts in DeepSeek's own 4-bit form in the memory of twelve cards, eight chats at once. It runs on our own engine.<br>
<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4#run-it">Install</a> · <a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4#speed">Measurements</a> · <a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine">The engine</a> · <a href="https://proprietarylegal.github.io/volta-v100-research/posts/volta-12x-amplify.html">How we built the first version</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4"><img alt="V100 Megaspeed Honeypot V-8: DeepSeek V4.1 Flash on eight V100s: at 128K it reads 11,457 tokens a second, writes 319 on code and begins to answer the next turn after 0.33 seconds" src="assets/deepseek-v8.png" width="100%"></a>
<br><b><a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4">V100 Megaspeed Honeypot V-8</a></b><br>
DeepSeek V4.1 Flash on eight cards, in a quantization of our own: 7,449 experts as DeepSeek made them, 7,911 in EXL3 at 2.4 bits on average.<br>
<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/blob/main/RUNNING.md">Install</a> · <a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4#speed">Measurements</a> · <a href="https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4">Model files</a> · <a href="https://proprietarylegal.github.io/volta-v100-research/posts/volta-8x-amplify.html">How we built it</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4"><img alt="V100 Megaspeed Honeypot V-4: DeepSeek V4.1 Flash on four V100s: it reads a 128K prompt at 6,804 tokens a second, writes 133 on code after a short prompt and begins to answer a short question after 0.33 seconds" src="assets/deepseek-v4.png" width="100%"></a>
<br><b><a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4">V100 Megaspeed Honeypot V-4</a></b><br>
DeepSeek V4.1 Flash on one board of four. The computer's memory holds every expert in DeepSeek's own 4-bit form; the cards hold two fifths of them as well.<br>
<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4/blob/main/RUNNING.md">Install</a> · <a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4#speed">Measurements</a> · <a href="https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4">Model files</a> · <a href="https://proprietarylegal.github.io/volta-v100-research/posts/volta-4x-amplify.html">How we built it</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ProprietaryLegal/DGX-MegaSpeed-Honeypot-DeepSeek-V4.1-Flash-1214-EXL3-2xDGX-Spark-TP2"><img alt="DGX Megaspeed Honeypot: DeepSeek V4.1 Flash on two DGX Sparks: it reads a 128K prompt at 5,561 tokens a second, writes 98 on code and begins to answer the next turn after 0.52 seconds" src="assets/deepseek-dgx.png" width="100%"></a>
<br><b><a href="https://github.com/ProprietaryLegal/DGX-MegaSpeed-Honeypot-DeepSeek-V4.1-Flash-1214-EXL3-2xDGX-Spark-TP2">DGX Megaspeed Honeypot</a></b><br>
DeepSeek V4.1 Flash on two DGX Sparks: our patches, settings and scripts on top of MiaAI-Lab's recipe and TensorFold.<br>
<a href="https://github.com/ProprietaryLegal/DGX-MegaSpeed-Honeypot-DeepSeek-V4.1-Flash-1214-EXL3-2xDGX-Spark-TP2#building-and-running">Install</a> · <a href="https://github.com/ProprietaryLegal/DGX-MegaSpeed-Honeypot-DeepSeek-V4.1-Flash-1214-EXL3-2xDGX-Spark-TP2#speed">Measurements</a> · <a href="https://huggingface.co/ProprietaryLegal/DGX-MegaSpeed-Honeypot-DeepSeek-V4.1-Flash-1214-EXL3-2xDGX-Spark-TP2">Model files</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-NemoChonk-Nano-95B-A7B-MXFP4-4x32GB-TP4"><img alt="V100 Megaspeed Honeypot V-4: Mistral 5 Nano (NemoChonk 95B) on four V100s: it reads a 15K prompt at 15,271 tokens a second, writes 324 on code and begins to answer the next turn after 0.13 seconds" src="assets/nemochonk-v4.png" width="100%"></a>
<br><b><a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-NemoChonk-Nano-95B-A7B-MXFP4-4x32GB-TP4">V100 Megaspeed Honeypot V-4</a></b><br>
Mistral 5 Nano (NemoChonk 95B) in Mistral's own 4-bit weights on one board of four. Together, 24 chats write code at 1,583 tokens a second.<br>
<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-NemoChonk-Nano-95B-A7B-MXFP4-4x32GB-TP4/blob/main/RUNNING.md">Install</a> · <a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-NemoChonk-Nano-95B-A7B-MXFP4-4x32GB-TP4#measurements">Measurements</a> · <a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-NemoChonk-Nano-95B-A7B-MXFP4-4x32GB-TP4/blob/main/docs/kernels.md">What we changed</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-1-to-V-8-Muse-Glimmer-1.5-30B-NVFP4-1-to-8x32GB"><img alt="V100 Megaspeed Honeypot V-1 to V-8: Muse Glimmer 1.5 30B: eight cards read a 30K prompt at 7,956 tokens a second and begin to answer the next turn after 0.27 seconds; four cards write 380 on code" src="assets/muse-v1-v8.png" width="100%"></a>
<br><b><a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-1-to-V-8-Muse-Glimmer-1.5-30B-NVFP4-1-to-8x32GB">V100 Megaspeed Honeypot V-1 to V-8</a></b><br>
Muse Glimmer 1.5 30B in Meta's own 4-bit weights on one, two, four or eight cards. One card writes code at 116 tokens a second.<br>
<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-1-to-V-8-Muse-Glimmer-1.5-30B-NVFP4-1-to-8x32GB/blob/main/RUNNING.md">Install</a> · <a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-1-to-V-8-Muse-Glimmer-1.5-30B-NVFP4-1-to-8x32GB#measurements">Measurements</a> · <a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-1-to-V-8-Muse-Glimmer-1.5-30B-NVFP4-1-to-8x32GB/blob/main/docs/kernels.md">What we changed</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-Qwen4-35B-A3B-NVFP4-4x16GB"><img alt="V100 Megaspeed Honeypot V-4: Qwen4 35B on four V100s of 16 GB: with NVLink it reads a 115K prompt at 16,660 tokens a second, writes 541 on code and begins to answer the next turn after 0.15 seconds" src="assets/qwen4-v4.png" width="100%"></a>
<br><b><a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-Qwen4-35B-A3B-NVFP4-4x16GB">V100 Megaspeed Honeypot V-4</a></b><br>
Qwen4 35B for four cards of 16 GB. The speeds shown are with NVLink; without it the server reads up to 9,746 tokens a second and writes code at 251. Measured on 32 GB cards held to 16 GB, not yet on real 16 GB cards.<br>
<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-Qwen4-35B-A3B-NVFP4-4x16GB/blob/main/RUNNING.md">Install</a> · <a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-Qwen4-35B-A3B-NVFP4-4x16GB#measurements">Measurements</a> · <a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-Qwen4-35B-A3B-NVFP4-4x16GB/blob/main/docs/kernels.md">What we changed</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4"><img alt="V100 Megaspeed Honeypot V-12: Inkling 2 Small on twelve V100s: at 128K it reads 11,070 tokens a second, writes 383 on code and begins to answer the next turn after 0.28 seconds" src="assets/inkling-v12.png" width="100%"></a>
<br><b><a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4">V100 Megaspeed Honeypot V-12</a></b><br>
Inkling 2 Small on twelve cards. The engine, the kernels and the text server are our own. Speeds measured before we repaired a fault that could stop the server.<br>
<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4/blob/main/RUNNING.md">Install</a> · <a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4#measurements">Measurements</a> · <a href="https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-Inkling-2-Small-NVFP4-12x32GB-PP3xTP4">Model files</a> · <a href="https://proprietarylegal.github.io/volta-v100-research/posts/inkling-2-small.html">How we built it</a>
</td>
</tr>
</table>

## Research and tools

<table>
<tr>
<td width="50%" valign="top">
<a href="https://proprietarylegal.github.io/volta-v100-research/"><img alt="Volta V100 research: every win and every loss" src="assets/research.png" width="100%"></a>
<br><b><a href="https://proprietarylegal.github.io/volta-v100-research/">Volta V100 research</a></b><br>
What the card can do, every optimization build by build, and how to write and test kernels for it.<br>
<a href="https://proprietarylegal.github.io/volta-v100-research/">Read it</a> · <a href="https://proprietarylegal.github.io/volta-v100-research/hardware.html">Hardware list</a> · <a href="https://github.com/ProprietaryLegal/volta-v100-research">Repository</a>
</td>
<td width="50%" valign="top">
<a href="https://proprietarylegal.github.io/volta-v100-research/posts/"><img alt="Blog: what won and what lost" src="assets/blog.png" width="100%"></a>
<br><b><a href="https://proprietarylegal.github.io/volta-v100-research/posts/">Blog</a></b><br>
One post a build: the problem that had to be solved, what won, what lost, and the speeds.<br>
<a href="https://proprietarylegal.github.io/volta-v100-research/posts/">Read it</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ProprietaryLegal/pli-volta-builder"><img alt="PLI Volta Builder: new models on old cards" src="assets/builder.png" width="100%"></a>
<br><b><a href="https://github.com/ProprietaryLegal/pli-volta-builder">PLI Volta Builder</a></b><br>
An agent skill for Claude Code and Codex that puts a large model on old NVIDIA cards and makes it fast. Install with <code>./install.sh --both</code>.<br>
<a href="https://github.com/ProprietaryLegal/pli-volta-builder">Repository</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ProprietaryLegal/pli-custom-quant"><img alt="PLI Custom Quant: make the model fit" src="assets/quant.png" width="100%"></a>
<br><b><a href="https://github.com/ProprietaryLegal/pli-custom-quant">PLI Custom Quant</a></b><br>
When the model and your chats do not fit together: which weights to keep, which to shrink, and a check against the original.<br>
<a href="https://github.com/ProprietaryLegal/pli-custom-quant">Repository</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ProprietaryLegal/v100-memory-clock"><img alt="V100 memory clock: 1,053 instead of 877.5 MHz" src="assets/memory-clock.png" width="100%"></a>
<br><b><a href="https://github.com/ProprietaryLegal/v100-memory-clock">V100 memory clock</a></b><br>
Raises the memory clock of a V100 in steps and tests each one. One of our twelve cards failed above stock. This version of the program has not run on a card yet.<br>
<a href="https://github.com/ProprietaryLegal/v100-memory-clock">Repository</a> · <a href="https://github.com/ProprietaryLegal/v100-memory-clock/blob/main/RESULTS.md">Results</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ProprietaryLegal/swift-1.5-v100"><img alt="Swift 1.5 on four V100s: the easy first build" src="assets/swift.png" width="100%"></a>
<br><b><a href="https://github.com/ProprietaryLegal/swift-1.5-v100">Swift 1.5 on four V100s</a></b><br>
UkisAI's 27B model with an unmodified engine release: the easiest way to try a V100 board.<br>
<a href="https://github.com/ProprietaryLegal/swift-1.5-v100">Repository</a>
</td>
</tr>
</table>

<details>
<summary><b>Earlier builds, superseded, kept as a record</b></summary>

They served DeepSeek-V4.1-Flash-1017. Their repositories alone do not make a running server.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ProprietaryLegal/Volta-Max-uPLIft-FP4-DeepSeek-V4.1-Flash-1017-NVFP4-8xV100-SXM2-PP2xTP4"><img alt="Volta Max uPLIft: superseded by V-8" src="assets/max-uplift.png" width="100%"></a>
<br><b><a href="https://github.com/ProprietaryLegal/Volta-Max-uPLIft-FP4-DeepSeek-V4.1-Flash-1017-NVFP4-8xV100-SXM2-PP2xTP4">Volta Max uPLIft</a></b><br>
As much of the routed work at NVIDIA's NVFP4 precision as fits on eight cards, every expert on the cards.
</td>
<td width="50%" valign="top">
<a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/tree/volta-split-1017"><img alt="Volta sPLIt: superseded by V-8" src="assets/split.png" width="100%"></a>
<br><b><a href="https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/tree/volta-split-1017">Volta sPLIt</a></b><br>
A 249 GB model with every expert in the memory of eight cards from 2018. Its Engram tables stay in the computer's memory.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ProprietaryLegal/Volta-Full-NVFP4-DeepSeek-V4.1-Flash-8xV100"><img alt="Volta Full NVFP4: superseded by V-8" src="assets/full-nvfp4.png" width="100%"></a>
<br><b><a href="https://github.com/ProprietaryLegal/Volta-Full-NVFP4-DeepSeek-V4.1-Flash-8xV100">Volta Full NVFP4</a></b><br>
Every routed expert at exactly NVFP4 precision on eight cards, the less-used ones served from host RAM.
</td>
<td width="50%" valign="top">
<a href="https://github.com/ProprietaryLegal/DGX-sPLIce-DeepSeek-V4.1-Flash-2xDGX-Spark-2xRTX3090-drafter-x86-offload"><img alt="DGX sPLIce: superseded by the DGX Megaspeed Honeypot" src="assets/dgx-splice.png" width="100%"></a>
<br><b><a href="https://github.com/ProprietaryLegal/DGX-sPLIce-DeepSeek-V4.1-Flash-2xDGX-Spark-2xRTX3090-drafter-x86-offload">DGX sPLIce</a></b><br>
Two DGX Sparks serve the model; an x86 machine holds the Engram tables in RAM over RDMA and runs the drafter on two RTX 3090s.
</td>
</tr>
</table>

</details>

## More

Components, earlier builds and mirrors of upstream work are under
[all repositories](https://github.com/ProprietaryLegal?tab=repositories).

PLI Labs is the open research arm of Proprietary Legal Intelligence. We publish methods, code and measured results
so you can inspect the work before hiring us. For AI systems on approved frontier APIs, private cloud or hardware
you own, [reach us through the contact page](https://proprietarylegal.ai/contact.html).

Proprietary Legal Intelligence LLC is a technology consultancy, not a law firm, and does not provide legal services or legal advice.
