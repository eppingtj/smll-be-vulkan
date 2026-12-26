# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Each release groups its entries under `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` and `Security`, and marks a breaking change inside the entry.

## [Unreleased]

## [0.14.0] - 2026-12-26

SMLL 0.14 and this package need Mach 8.24.10 or newer in the 8 series.

### Added

- Attention runs as one command for prompts with heads of depth 64 or less, and for one or two query rows whose heads share keys and values. On an RTX 2080 SUPER a prompt of 512 tokens takes 8 to 21% less time on SmolLM2, and 135M in `single` goes from 194 to 219 tokens a second. Other shapes keep separate commands ([#46](https://github.com/briar-systems/smll-be-vulkan/issues/46)).

### Changed

- Elementwise operations with a 16-bit output write two elements at a time where the output lies side by side, without atomics ([#87](https://github.com/briar-systems/smll-be-vulkan/issues/87)).
- Large products of `half` and `bfloat` use small tiles where the last round of workgroups would leave cores idle. On a Radeon 8060S SmolLM2-1.7B in `half` reads 34% more tokens a second of a 512-token prompt. On an RTX 2080 SUPER such prompts take 2 to 4% longer, which the attention above more than makes up for ([#86](https://github.com/briar-systems/smll-be-vulkan/issues/86)).
- The backend moves to SMLL 0.14.

## [0.13.0] - 2026-12-25

### Added

- `smll_be_vk.paged` attends for a batch of sequences straight over its pool of blocks, through `Batch.decode` of `smll.models.llama_batch`. Open it with `paged.open` and attach it with `paged.decode`. SmolLM2-360M in `half` on an RTX 2080 SUPER goes from 622 to 963 tokens a second over 32 sequences and from 518 to 726 over 16 ([#51](https://github.com/briar-systems/smll-be-vulkan/issues/51)).

### Changed

- Rotary embeddings run as one command in a kernel of their own, in place of three products. On an RTX 2080 SUPER one sequence of SmolLM2-135M goes from 151 to 164 tokens a second and one of 360M from 120 to 127, both with `--compact` in `demo/chat` ([smll#216](https://github.com/briar-systems/smll/issues/216)).
- The backend moves to SMLL 0.13.

## [0.12.0] - 2026-12-25

### Changed

- Convolutions of 3 by 3 filters in `single` with at least 32 channels run as Winograd F(2x2, 3x3), and other convolutions get more tile shapes. ResNet-18 takes 15.3 ms of device time for 16 images on an RTX 2080 SUPER instead of 20.4 ([#73](https://github.com/briar-systems/smll-be-vulkan/issues/73)).
- Dense products in `single` take less time on a device with 25 KiB of shared memory. One of 2048 by 2048 takes 2.8 ms instead of 3.6 ([#73](https://github.com/briar-systems/smll-be-vulkan/issues/73)).
- Products of several rows with packed weights run on cooperative matrices. SmolLM2-1.7B in `int8` reads 512 tokens in 153 ms instead of 402 ([#72](https://github.com/briar-systems/smll-be-vulkan/issues/72)).
- The first commands after a wait are submitted sooner. A token of SmolLM2-135M takes 7.96 ms instead of 8.59, and one of 360M with `--compact` 11.42 instead of 12.16 ([#74](https://github.com/briar-systems/smll-be-vulkan/issues/74)).
- Staging buffers hold 16 MiB instead of 4, three to a device ([#73](https://github.com/briar-systems/smll-be-vulkan/issues/73)).
- The backend moves to SMLL 0.12.

### Fixed

- A buffer larger than 32 MiB no longer takes 64 MiB of device memory. 20 buffers of 33 MiB take 665 MiB instead of 1285 ([#79](https://github.com/briar-systems/smll-be-vulkan/issues/79)).

## [0.11.0] - 2026-12-25

### Added

- Cooperative matrices of 16 by 8 by 16 and 8 by 8 by 16, for devices that do not multiply 16 by 16 by 16. Of the sizes a device lists, the backend takes the one with the most multiplications in an instruction ([#48](https://github.com/briar-systems/smll-be-vulkan/issues/48)).

### Changed

- Dense products in 16 bits take less time. On an RTX 2080 SUPER one of 2048 by 2048 takes 0.58 ms instead of 1.02. SmolLM2-1.7B in `half` reads 512 tokens in 130 ms instead of 181, and 44 in 23 ms instead of 59 ([#48](https://github.com/briar-systems/smll-be-vulkan/issues/48)).
- Products of several rows with packed weights have a kernel of their own. The same model reads 512 tokens in 388 ms instead of 480 in `int8`, and in 382 instead of 487 in `int4` ([#48](https://github.com/briar-systems/smll-be-vulkan/issues/48)).
- RMS and layer normalization have a kernel of their own. SmolLM2-360M generates 92 tokens a second instead of 88 ([#66](https://github.com/briar-systems/smll-be-vulkan/issues/66)).
- Cooperative matrices need a device with 20 KB of shared memory and four subgroups in a workgroup. Other devices multiply by the tiled kernel ([#68](https://github.com/briar-systems/smll-be-vulkan/issues/68)).
- The backend moves to SMLL 0.11.

## [0.10.0] - 2026-12-25

### Changed

- The backend moves to SMLL 0.10, whose training updates and gradient clipping take less time on the device. The kernels are those of 0.9.0.

## [0.9.0] - 2026-12-24

### Added

- The device multiplies by weights in four bits with a scale and a min, `quant.Format.int4_min` of SMLL, so GGUF files of type `Q4_K` and `Q4_1` run in 20 bytes for 32 weights instead of 36. It is as fast as `int4` ([#49](https://github.com/briar-systems/smll-be-vulkan/issues/49)).

### Changed

- The backend moves to SMLL 0.9.

## [0.8.0] - 2026-12-24

### Added

- The device times its commands and transfers through `backend.profile_start`, `backend.profile_label` and `backend.profile_stop` of SMLL when its queue has timestamps. A sample does not hold the wait for the commands before it. With kernels of about 5 us it costs 7 to 9% on a Radeon 8060S, and nothing is recorded when it is off ([#44](https://github.com/briar-systems/smll-be-vulkan/issues/44)).

### Changed

- The backend moves to SMLL 0.8, with which reading a tensor waits for the device once instead of twice ([smll#181](https://github.com/briar-systems/smll/issues/181)).

## [0.7.0] - 2026-12-24

### Added

- `compile` makes a `backend.Kernel` of a SPIR-V compute module that a `Program` describes, for `kernel.custom` of SMLL. A custom kernel runs in order with the built-in commands and without a manual sync. The module targets Vulkan 1.1 without optional features, and code or limits that do not fit the device are refused before the driver sees them ([#43](https://github.com/briar-systems/smll-be-vulkan/issues/43)).

### Changed

- **Breaking:** the backend moves to SMLL 0.7 and answers its `backend.Query` and `backend.Kind`. A project that depends on both moves with it ([smll#124](https://github.com/briar-systems/smll/issues/124)).
- Tensors in `int8` and `uint8`, which are new in SMLL 0.7, are refused. Only the CPU stores them for now ([#56](https://github.com/briar-systems/smll-be-vulkan/issues/56)).

## [0.6.0] - 2026-12-23

### Added

- Compiled pipelines can be kept between runs through `Config`, `configured` and `cache` ([#33](https://github.com/briar-systems/smll-be-vulkan/issues/33)). Bytes from another device, driver or release, or a damaged file, are ignored, and the backend does no file I/O itself. Every device now has a pipeline cache, which also lets NVIDIA's own disk cache work: the first answer of SmolLM2-1.7B in a new process starts after 138 ms instead of 1133 ms on an RTX 2080 SUPER, or after 126 ms with bytes from an earlier run.

### Changed

- The backend moves to SMLL 0.6.

## [0.5.0] - 2026-12-23

### Changed

- **Breaking:** the backend needs Mach 8.24.0, which fixes wrong code in optimized builds, and moves to SMLL 0.5, mach-std 11 and mach-vk 0.14. A project that depends on them moves with it.
- Convolutions with few filters in each group read the channels of a tap together where they lie closer than neighbouring pixels and cover at least 32 bytes, as with channels last. On a Radeon 8060S, 16 groups of 32 inputs to 4 outputs over 16 images of 112 by 112 take 8.5 ms instead of 139 in `single` and 3.9 instead of 39 in `half`. On an RTX 2080 SUPER they take 8.0 ms instead of 29 and 5.4 instead of 29. Dense images, depthwise convolutions and filter gradients take as long as before ([#24](https://github.com/briar-systems/smll-be-vulkan/issues/24)).

## [0.4.0] - 2026-12-22

### Added

- `Operation.adam` runs fused Adam and AdamW updates and check passes in a single compute shader (`src/adam.mach`) for `single` state with `single`, `half` or `bfloat` gradients on devices where `maxPerStageDescriptorStorageBuffers` is at least 5 ([#34](https://github.com/briar-systems/smll-be-vulkan/issues/34), [smll#49](https://github.com/briar-systems/smll/issues/49)). Devices with 4 storage buffers per stage keep using the existing separate commands. On a Radeon 8060S, SmolLM2-135M optimizer time drops from 75.2 ms to 28.5 ms in `single` unclipped (84.5 ms to 38.0 ms with `opt.clip`) and from 79.8 ms to 32.6 ms in `half` unclipped (94.2 ms to 42.5 ms with `opt.clip`), optimizer peak memory drops from 1,566 MiB to 1,134 MiB in `single` and from 2,133 MiB to 1,647 MiB in `half`, and the `demo/vulkan` MLP training step drops from 0.278 ms to 0.174 ms.

### Changed

- SMLL 0.4.0 or later is required, which adds `Command.more`, `Operation.adam` and `kernel.adam` ([#34](https://github.com/briar-systems/smll-be-vulkan/issues/34)).

## [0.3.0] - 2026-12-22

### Added

- Dense products of two `half` operands run on the matrix units of a device that has Vulkan 1.3 and `VK_KHR_cooperative_matrix`, and add in `single` ([#8](https://github.com/briar-systems/smll-be-vulkan/issues/8)). Products too small to gain from it, and every product on another device, run as before. On an RTX 2080 SUPER, a 2048 by 2048 product takes 0.94 ms instead of 3.7. SmolLM2-1.7B with its weights and activations in `half` reads a prompt of 512 tokens in 139 ms instead of 462. Weights in `half` under activations in `single` gain nothing.
- Dense products of two `bfloat` operands run on the matrix units too, where the device also has `VK_KHR_shader_bfloat16` ([#30](https://github.com/briar-systems/smll-be-vulkan/issues/30)). On an RTX 2080 SUPER, a 2048 by 2048 product takes 0.93 ms instead of 3.5. SmolLM2-1.7B with its weights and activations in `bfloat` reads a prompt of 512 tokens in 132 ms instead of 444.

### Changed

- Mach 8.23.0 and mach-vk 0.13.0 are required, for shaders with matrices in `bfloat` ([#30](https://github.com/briar-systems/smll-be-vulkan/issues/30)). Compilers before 8.22.0 build a softmax over long rows wrong in the debug profile, and let a driver fuse operations that no kernel permits ([#16](https://github.com/briar-systems/smll-be-vulkan/issues/16)).
- A convolution adds its bias in the pass that computes it instead of one more over the whole output, for the output and the image, in every real precision and with a bias in any of them ([#26](https://github.com/briar-systems/smll-be-vulkan/issues/26)). On an RTX 2080 SUPER, a folded ResNet-18 on 16 images takes 14.5 ms instead of 15.4 in `single`, 18.0 instead of 19.2 in `half` and 15.5 instead of 16.6 in `bfloat`. The first use of a kernel with a bias builds a pipeline of its own.
- SMLL 0.3.0 and mach-std 10.23.0 are required.

### Fixed

- The maxima of windows and the probabilities of scores without added terms run in the kernels made for `half` and `bfloat`, and no longer in the slower ones for operands of different precisions. On an RTX 2080 SUPER, the maxima of 3 by 3 windows with stride 2 over 16 images of 64 channels at 112 by 112 take 0.32 ms instead of 0.38 in `half` and 0.21 instead of 0.33 in `bfloat`.

## [0.2.0] - 2026-12-22

Runs the commands SMLL 0.2.0 added for convolutions, scales and shifts, softmax and pooling in kernels of their own. On an RTX 2080 SUPER, SmolLM2-135M in `bfloat` writes 124 tokens a second instead of 60.

### Added

- Convolutions run in kernels of their own instead of through a matrix of patches, for the output, the image and the filters, in every real precision and in any mix of them ([#7](https://github.com/briar-systems/smll-be-vulkan/issues/7)).
- A scale and shift of an image runs in one kernel instead of a multiplication and an addition with a buffer between them, in every real precision and in any mix of them ([#14](https://github.com/briar-systems/smll-be-vulkan/issues/14)). Batch normalization by running statistics uses it. On an RTX 2080 SUPER, ResNet-18 on 16 images takes 17.5 ms instead of 18.9 in `single`, 21.6 instead of 23.5 in `half` and 18.7 instead of 20.3 in `bfloat`.
- The probabilities of a softmax, with its scale, causal limit and added terms, and the gradient of its scores each run in one kernel, in every real precision and in any mix of them ([#18](https://github.com/briar-systems/smll-be-vulkan/issues/18)). On an RTX 2080 SUPER, SmolLM2-135M in `single` reads a prompt of 512 tokens in 59.7 ms instead of 80.8 and takes 7.1 ms instead of 15.8 for each token after it.
- The greatest pixels of windows, and the gradient of the image from theirs, run in kernels instead of through a copy of every window, in every real precision and in any mix of them ([#20](https://github.com/briar-systems/smll-be-vulkan/issues/20)). On an RTX 2080 SUPER, ResNet-18 on 16 images takes 15.8 ms instead of 17.3 in `single`, and a training step of the convolutional network of `demo/mnist` 2.7 ms instead of 3.2.
- Normalization and sparse cross-entropy accept rows over several matrices in one command.

### Changed

- Depthwise and grouped convolutions with few filters in each group read an image with channels last in the order it lies in memory, and so do averages over windows ([#22](https://github.com/briar-systems/smll-be-vulkan/issues/22)). On an RTX 2080 SUPER, 64 depthwise 3 by 3 filters with stride 2 over 16 such images of 112 by 112 take 0.24 ms instead of 5.6.
- SMLL 0.2.0 or newer in the 0.2 series is required.
- The kernels of products, convolutions and the scale and shift state that a multiplication and an addition may round once. Drivers did this already, because the compiler did not forbid it. The statement keeps their speed with a compiler that does ([#16](https://github.com/briar-systems/smll-be-vulkan/issues/16)).
- A pipeline is built when a command first needs it. Opening a device is quicker, and the first use of each kernel takes longer where the driver has no cached build of it.

## [0.1.1] - 2026-12-22

Makes text generation with dense weights faster. It works with SMLL 0.1.0.

### Changed

- Products of one row or one column with `single`, `half` and `bfloat` weights read whole vectors of elements, as packed weights already did in part. On an RTX 2080 SUPER one row through 8192 by 2048 `bfloat` weights takes a fifth of the time it did ([#9](https://github.com/briar-systems/smll-be-vulkan/issues/9)).
- Products of packed weights read `half` and `bfloat` activations as whole vectors, which was only done for `single`.
- The shaders of tiled products and of one-row products are modules of their own, so their workgroup memory no longer limits how many workgroups the other kernels run at once.
- Mach 8.20.3 or newer in the 8 series is required, because earlier compilers can use wrong values in optimized x86-64 builds ([mirl#1456](https://github.com/briar-systems/mirl/issues/1456)).

## [0.1.0] - 2026-12-21

The first release, for [SMLL 0.1.0](https://github.com/briar-systems/smll/releases/tag/v0.1.0). It needs Mach 8.20.2 or newer in the 8 series, as SMLL does.

### Added

- A Vulkan 1.1 device for SMLL that needs no optional device feature and runs every command SMLL records, for training and inference.
- Tensors in binary32, binary16, bfloat16 and 32-bit integers.
- Products with INT8 and INT4 weights, for inference.
- Uploads, commands and downloads recorded into a ring of frames, so a training step queues without waiting for the device until something is read back.
