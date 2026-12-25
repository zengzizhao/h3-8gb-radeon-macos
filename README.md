# MiniMax H3 on an 8 GB Radeon RX 6650 XT (macOS): real timings, the bug that blocked it, and the patch

An 8 GB Radeon on macOS can generate MiniMax H3 video with sound. The fastest setup I measured took **12 min 22 s for a 2.3-second clip at 384×256**.

It needs 64 GB of RAM, about 120 GB of weights, and a small patch that isn't merged upstream yet. Without the patch, none of my runs got past loading the text encoder.

![Left: pi-H3, 4 steps. Right: 50 steps with rough mode 2. Same prompt, same seed.](images/4-steps-vs-50-steps.gif)

**Is this for you?**

| Your machine | What to expect |
|---|---|
| macOS + discrete AMD GPU | This guide. You need the patch. |
| Linux or Windows + newer Radeon | Start with the official release. The [project README](https://github.com/nihui/h3-ncnn-vulkan) has RX 9060 XT benchmarks. |
| Apple silicon | Not tested here. The patch doesn't change anything for you. |
| 32 GB of RAM | Not tested. My runs peaked at 41–48 GB. |

## What I ran it on

- Radeon RX 6650 XT, 8 GB (no cooperative matrix support, no BF16 storage support)
- Core i5-13400F, 64 GB RAM
- macOS 26.0, MoltenVK 1.4.2
- Weights on a USB SSD, which cost me a lot of time (see below)
- [h3-ncnn-vulkan](https://github.com/nihui/h3-ncnn-vulkan) at commit `89642ea` (Dec 14, 2026) plus my patch

A newer release, `20261222`, came out after these runs. I haven't completed a full run on it, so treat every number here as specific to the commit above.

## The timings

384×256, 56 frames at 24 fps, with audio. One run each. Raw output is in [`logs/`](logs/).

| Stage | pi-H3, 4 steps | 50 steps, rough mode 2 |
|---|---|---|
| Encode the prompt | 258.5 s | 295.6 s |
| Load the video model | 244.2 s | 188.5 s |
| **Generate** | **143.1 s** | **1552.0 s** |
| Decode video and audio | 93.6 s | 82.2 s |
| **Total** | **12 min 22 s** | **35 min 21 s** |
| Peak memory footprint | 47.7 GB | 41.5 GB |

Two things to take from this:

1. **Use the 4-step adapter.** Time per step is similar in both columns (about 36 s and 32 s). The step count makes the difference.
2. **Most of the 4-step run isn't generation.** Prompt encoding and model loading took 68% of the total, and both read tens of GB from disk. Put the weights on an internal SSD if you can.

## Set it up

### 1. Download the weights (about 120 GB)

Do step 2 first if you like: these commands assume you run everything from the root of the `h3-ncnn-vulkan` folder.

```shell
hf download nihui-szyl/h3-ncnn --local-dir models \
    --include 'h3/LICENSE' \
    --include 'h3/NOTICE' \
    --include 'h3/processor/*' \
    --include 'h3/text_encoder/*' \
    --include 'h3/vae/decoder.ncnn.*' \
    --include 'h3/audio_vae/decoder.ncnn.*' \
    --include 'h3/transformer/pi-h3.safetensors' \
    --include 'h3/transformer/fl2va/transformer-core.ncnn.*' \
    --include 'h3/transformer/fl2va/fixed-build/modulations.ncnn.*' \
    --include 'h3/transformer/fl2va/fixed-modulations-bf16-steps50-none.bin' \
    --include 'h3/transformer/fl2va/fixed-modulations-bf16-pi-h3-4step-none.bin'
```

Then get the `pi_h3_4step_adapter` folder from [Lakonik/pi-H3](https://huggingface.co/Lakonik/pi-H3). Keep the folder name: the engine uses it to pick the sampling preset.

### 2. Build with the patch

The patch is [PR #61](https://github.com/nihui/h3-ncnn-vulkan/pull/61). If it has been merged by the time you read this, use the official release and skip this step.

You need Xcode command line tools, CMake, Ninja, NASM, and a static MoltenVK library.

```shell
git clone https://github.com/nihui/h3-ncnn-vulkan.git
cd h3-ncnn-vulkan
git fetch origin pull/61/head:pr61
git checkout pr61
git submodule update --init --recursive --depth 1

cmake -S src -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
    -DVulkan_LIBRARY=/path/to/libMoltenVK.a
cmake --build build --parallel 8
```

### 3. Generate a clip

```shell
./build/h3-ncnn-vulkan -m models/h3 \
    -p "A man in a bamboo hat stands on a stone bridge in light rain, camera slowly pushes in." \
    -s 384,256 -f 49 -r 42 \
    --lora pi_h3_4step_adapter/diffusion_pytorch_model.safetensors \
    -o out.webm
```

I asked for 49 frames and got 56. The engine rounds the frame count up to a length the model supports.

To check the memory plan first without generating anything, add `--estimate-memory`.

## Why it failed before the patch

The error looked like this, even with `--vram-budget 1024`:

```
Text encoder cannot fit (... VRAM 0 ...)
```

So I printed what the driver was reporting:

```
before loading   budget 8176 MiB   usage     0 MiB
after loading    budget 8176 MiB   usage 45566 MiB
```

An 8 GB card can't be using 45 GB. On a discrete GPU, MoltenVK's figure also includes buffers that live in system RAM. The engine concluded it was 38 GB over budget, cut its VRAM plan to zero, and stopped.

The patch ignores that figure on MoltenVK with a discrete GPU, and has the engine count its own allocations instead. It adds 19 lines and removes 1. Other drivers aren't affected.

There's a similar-looking report from [Windows with an RTX 3060 Ti](https://github.com/nihui/h3-ncnn-vulkan/issues/11). I've only tested macOS, so I can't say whether the cause is the same.

## Why it's slow: the model doesn't fit

I expected the GPU itself to be the limit. Where the weights live mattered more.

In a trace of the feed-forward layers, 43 of 50 had their weights in system RAM, so the GPU had to read them over PCIe:

| Weights stored in | Read speed | One layer, same code |
|---|---|---|
| VRAM | 256.7 GB/s | 0.28 s |
| System RAM, over PCIe | 13.3 GB/s | 1.07 s |

The layer times come from a standalone benchmark that uses the engine's real layer sizes. The math is identical, and it's **3.8× slower** when the weights sit in system RAM.

I also checked this in the engine: I predicted that pushing the remaining 7 layers out of VRAM would raise a step from 31.8 s to about 35.4 s. It came out at 34.8 s.

If you're buying a card for local video models, check whether the weights fit in VRAM before you compare compute specs.

## Quick troubleshooting

| What you see | Likely cause | What to try |
|---|---|---|
| `Text encoder cannot fit (... VRAM 0 ...)` on macOS with a discrete GPU | The bug above | Build with PR #61 |
| Minutes of disk activity before step 1 | It's reading tens of GB of weights | Move them to an internal SSD |
| Output is longer than you asked for | Frame counts are rounded up | Expected behavior |
| `dlopen failed ... libvulkan.1.dylib` at startup | My build printed this and still worked | Ignore it if the GPU is listed right after |

## Should you bother?

**Yes**, if you already own the hardware and want to try prompts locally or tinker with the engine.

**No**, if you want to produce finished video. Twelve minutes for two seconds at 384×256 is too slow for that. I wouldn't buy an 8 GB card for this.

If you try it on another Radeon, I'd like to see your numbers: card, OS, RAM, seconds per step, and where the weights are stored.

---

*I diagnosed the bug and wrote the patch with Claude Code, and drafted this post with it too. The timings come from logs on my own machine. The clips are AI-generated with MiniMax H3.*

If you also make 2D games: I sell [a browser tool](https://blademakesgames.itch.io/ai-video-to-game-sprites) that turns AI video clips into character sprites and a Godot scene. It's $9, and there's a free version.
