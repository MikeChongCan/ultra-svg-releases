# UltraSVG

UltraSVG turns an image into editable SVG code on your Mac. It runs the
[baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) model on-device with
[MLX Swift](https://github.com/ml-explore/mlx-swift) on Apple Silicon. Nothing leaves your Mac.

Drop an image, press **Convert**, see the SVG code while it is written and a preview when it is
done, then save or copy the SVG.

## Download

**[Download the latest UltraSVG (DMG)](https://github.com/MikeChongCan/ultra-svg-releases/releases/latest/download/UltraSVG.dmg)**

All versions and release notes: [Releases](https://github.com/MikeChongCan/ultra-svg-releases/releases).

Open the DMG and drag UltraSVG to Applications. The app is signed with a Developer ID and
notarized by Apple. It updates itself with [Sparkle](https://sparkle-project.org)
(UltraSVG > Check for Updates..., or the automatic check in Settings).

## Requirements

- A Mac with Apple Silicon (M1 or later).
- macOS 26 or later.
- About 5 to 6 GB of free memory while it converts (peak about 5.3 GB with the 4-bit weights).
- Disk space for the model weights. The app downloads them on the first launch:
  4-bit (default, recommended) about 2.7 GB. 8-bit and bf16 are larger and optional.

The weights are stored in `~/Library/Application Support/UltraSVG/Models/`.

## About this repository

This repository holds only the releases (DMG and zip files on the
[Releases](https://github.com/MikeChongCan/ultra-svg-releases/releases) page) and the Sparkle
update feed `appcast.xml`. The source code repository is private.

## License

UltraSVG is free to download and use. It is not open source; its source code is not public.

Third-party components and their licenses:

- Model: [Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG), Copyright (c) 2026 Baidu,
  MIT License.
- MLX weights: [Xylolabs/Unlimited-SVG-MLX-4bit](https://huggingface.co/Xylolabs/Unlimited-SVG-MLX-4bit)
  (also `-8bit`, `-bf16`) by Xylolabs, MIT License (quantized for MLX from baidu/Unlimited-SVG).
- Also uses MLX Swift and mlx-swift-lm (MIT, Apple), swift-transformers (Apache-2.0, Hugging Face),
  Sparkle (MIT), and code ported from mlx-vlm (MIT) and Pillow (MIT-CMU).

The app does not include the weights. It downloads them from Hugging Face.
