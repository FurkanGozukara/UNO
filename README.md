<!-- SECOURSES:START -->
<div align="center">

# ByteDance UNO App: Subject-Driven Images From 1 to 4 Reference Photos

**A Gradio app for ByteDance UNO on FLUX Dev: give it up to four reference pictures and a prompt, and it places those subjects together in a new image.**

<a href="https://www.patreon.com/posts/126674316"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="ByteDance UNO Gradio App: 1-Click Installers for Windows &amp; Cloud"></a>
<a href="https://furkangozukara.com/apps/bytedance-uno-gradio-app-1-click-installers-for-windows-cloud/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/@SECourses"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This copy is made for SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[ByteDance UNO Gradio App: 1-Click Installers for Windows & Cloud](https://www.patreon.com/posts/126674316)**
>
> Not a member, or have a question about the SECourses files? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [bytedance/UNO](https://github.com/bytedance/UNO)

UNO is a customization method from ByteDance. It adds reference images to FLUX, so a product, a character or an object from your photos appears in a newly generated scene. The model and training code come from [bytedance/UNO](https://github.com/bytedance/UNO).

SECourses added `app_secourses.py`, an improved interface for local use. The Windows installer from Patreon downloads this repository, and the app fetches FLUX Dev and the UNO files during the first generation.

## What you get

- One to four reference images with a text prompt.
- Choice of model variant, with FLUX Dev FP8 selected at the start, and an offload option to save VRAM.
- 512x512 uses 14.5 GB of VRAM. Sizes near 512 are the most stable, and the sliders go up to 2048.
- Works with RTX 5000 series GPUs through precompiled Flash Attention.

## Screenshots

![screencapture-127-0-0-1-7860-2025-04-15-03_30_58](https://github.com/user-attachments/assets/6a74204c-8741-4a1d-b6f4-eb2c2c02829a)

![screencapture-127-0-0-1-7860-2025-04-15-03_31_30](https://github.com/user-attachments/assets/bcb10efd-503e-4d3b-88ff-7b6eb5af31e3)

![screencapture-127-0-0-1-7860-2025-04-15-03_34_06](https://github.com/user-attachments/assets/f7eca49e-d161-49c2-b02f-84b16341d5ad)

## Files in this repository

- `app_secourses.py`: the SECourses app. `app.py` is the original demo.
- `inference.py`: image generation from the command line.
- `train.py`: the training code of the original project.
- `uno/`, `config/`, `datasets/`, `assets/`: model code, settings and example pictures.

## 📖 Guides on furkangozukara.com

- [ByteDance UNO Gradio App: 1-Click Installers for Windows & Cloud](https://furkangozukara.com/apps/bytedance-uno-gradio-app-1-click-installers-for-windows-cloud/): ByteDance UNO improved Gradio app with 1-click installers; it downloads FLUX Dev and all needed models automatically and supports RTX 5000 series GPUs.
- [AI Image Editing Tutorials: Inpainting, Qwen Image Edit, FLUX Kontext & More](https://furkangozukara.com/playlists/ai-image-editing-tutorials-inpainting-qwen-image-edit-flux-kontext/): Edit photos with AI by typing what to change: inpainting and outpainting, Qwen Image Edit, FLUX Kontext, background removal, relighting and virtual try-on.
- [Qwen Image Edit 2511 in ComfyUI: Setup, FP8 vs Int8, Speed](https://furkangozukara.com/guides/qwen-image-edit-comfyui/): Qwen Image Edit 2511 in ComfyUI: setup per install type, fp8mixed vs int8 explained, repeatable seeds, RTX 5090 timings (turbo 6.3 s fp8, 4.3 s int8).
- [FLUX Kontext Dev Tutorial: Local Image Editing on Windows](https://furkangozukara.com/apps/flux-kontext-dev-tutorial-local-image-editing-on-windows/): FLUX Kontext Dev edits any part of an image with just a prompt, no mask or ControlNet, and can restore, colorize, outpaint and combine images in SwarmUI.
- [AI Image Generation and Editing Apps](https://furkangozukara.com/topics/ai-image/): Text-to-image and image editing apps and guides: Qwen Image, FLUX, HiDream, SANA, Forge, Automatic1111, InstantID, IC-Light, background removal and more.

## 🧩 Related SECourses apps and posts

- **[Qwen Image Edit 2511 Tutorial: 12-Case Comparison With 2509](https://www.patreon.com/posts/146665250)**: Qwen Image Edit 2511 is a free, open source image editor that challenges Nano Banana Pro, with native 2560x2560 output in 12 steps, even on 6 GB GPUs. ([guide](https://furkangozukara.com/apps/qwen-image-edit-2511-tutorial-12-case-comparison-with-2509/))
- **[SwarmUI Auto Installer & Ultimate Image and Video Model Downloader](https://www.patreon.com/posts/114517862)**: SwarmUI auto installer with extensions plus a unified AI models downloader for SwarmUI, ComfyUI, Automatic1111 and Forge, with 105 ready SwarmUI presets. ([guide](https://furkangozukara.com/apps/swarmui-auto-installer-ultimate-image-and-video-model-downloader/))
- **[SECourses Upscaler Pro: SeedVR2 & FlashVSR+ Video and Image Upscaler](https://www.patreon.com/posts/150202809)**: SECourses Upscaler Pro turns low-resolution videos and images into sharp 1080p, 2K and 4K results with nine AI engines in one standalone app. ([guide](https://furkangozukara.com/apps/secourses-upscaler-pro-seedvr2-flashvsr-video-and-image-upscaler/))

## ❓ Questions and answers

**Where do I download the UNO installer?**

The zip file is in the [ByteDance UNO post on Patreon](https://www.patreon.com/posts/126674316). Installation and model downloads are automatic.

**How much VRAM does UNO need?**

The app lists 14.5 GB for a 512x512 image. Turn on offload when your card has less free memory.

**Can UNO combine several people or objects?**

Yes. Load up to four reference images and describe in the prompt how they should appear together.

**What can I use for newer reference image editing?**

Qwen Image Edit 2511 does this in ComfyUI and SwarmUI. The tutorial linked above compares 12 cases.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

<!-- SECOURSES:END -->
