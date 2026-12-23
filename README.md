<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/wordmark-dark.svg">
    <img src="assets/readme/wordmark.svg" alt="hdCarWash" width="434">
  </picture>
</p>

# AI video from your Solaris viewport.

hdCarWash renders your Houdini scene, sends that image to ComfyUI, and brings back a 25-frame video based on it.

<br>

<a href="#01-install"><img src="assets/readme/build-hdcarwash.svg" alt="Build hdCarWash" height="64"></a>

<sub>v0.2.0 · Windows 10 or 11 · Built against Houdini 21.0.729<br>Needs ComfyUI with LTX-2.3 nodes and a GPU with 24 GB of memory. Tested on an RTX 4090.</sub>

<br>

| Go to | When you want to |
|:---|:---|
| **[01 Install](#01-install)** | Build the renderer and add the models |
| **[02 Make a video](#02-make-a-video)** | Turn a scene into video |
| **[03 Settings](#03-settings)** | Change the prompt, seed or strength |
| **[04 When you get stuck](#04-when-you-get-stuck)** | Fix something that isn't working |
| **[05 Reference](#05-reference)** | Read the design, limits and license |

<img src="assets/readme/section-1.svg" alt="Section 1 of 5" width="100%" height="80">

## 01 Install

There is no ready-made download. You compile it with Visual Studio 2022, CMake and Python 3.

<br>

**1. Build and deploy**

Close Houdini first. In a Command Prompt, from this folder:

```bat
cmake -B build -G "Visual Studio 17 2022" -A x64 -DCMAKE_PREFIX_PATH="C:/Program Files/Side Effects Software/Houdini 21.0.729/toolkit/cmake"
python deploy_hdcarwash.py --houdini-version 21.0.729
```

The second command compiles hdCarWash and copies it into your Houdini preferences folder.

<br>

**2. Add the four models**

Put each file in this folder inside ComfyUI's `models` folder:

| Folder | File |
|:---|:---|
| `diffusion_models` | `ltx-2.3-22b-distilled_transformer_only_fp8_input_scaled_v3.safetensors` |
| `checkpoints` | `ltx-2.3-22b-distilled-fp8.safetensors` |
| `text_encoders` | `gemma_3_12B_it_fp4_mixed.safetensors` |
| `vae` | `LTX23_video_vae_bf16.safetensors` |

**Skip `download_models.ps1` for now.** When checked on 23 December 2026, the Hugging Face page it points to didn't hold these files.

<img src="assets/readme/section-2.svg" alt="Section 2 of 5" width="100%" height="80">

## 02 Make a video

**1. Start ComfyUI** on port 8188.

**2. Open Houdini** and build a Solaris scene with geometry, a camera and lights.

**3. Add a Render Settings LOP** and choose **CarWash** as the renderer.

**4. Set your prompt,** then wait. Your scene stays on screen until the first AI frame arrives.

<br>

```mermaid
flowchart TD
    accTitle: How hdCarWash makes a video
    accDescr: You change the scene or prompt. hdCarWash renders an image and ComfyUI makes 25 frames from it. hdCarWash saves the frames, and you see the first one in the viewport.
    A["You change<br/>the scene"] --> B["Image<br/>rendered"]
    B --> C["ComfyUI makes<br/>25 frames"]
    C --> D["Frames<br/>saved"]
    D --> E["You see<br/>frame one"]
    classDef default fill:#CFCFCF,stroke:#0A0A0A,stroke-width:1.5px,color:#0A0A0A
    classDef software fill:#FF7759,stroke:#0A0A0A,stroke-width:2.5px,color:#0A0A0A
    class B,C,D software
    linkStyle default stroke:#808080,stroke-width:2px
```

<sub>Orange is hdCarWash and ComfyUI. Gray is you. If nothing changes, it doesn't generate again.</sub>

<br>

**Your frames are in `C:/CarWashRenders`,** in a new folder for each video. A `carwash.json` file beside them records the prompt and settings.

<img src="assets/readme/section-3.svg" alt="Section 3 of 5" width="100%" height="80">

## 03 Settings

| Setting | Default | What it does |
|:---|:---|:---|
| **Prompt** | photorealistic 3D render… | Says what to make |
| **Negative prompt** | blurry, low quality, distorted | Says what to avoid |
| **Conditioning strength** | 0.8 | Sets how closely the video follows your render |
| **Seed** | 42 | Picks the starting noise |
| **Deterministic mode** | Off | Keeps the seed fixed, so you can repeat a result |

**No CarWash tab?** It isn't confirmed to appear yet. Set the `carwash:*` attributes on your `RenderSettings` prim instead.

**[See every setting and its attribute name](docs/guide.md#render-settings)**

<img src="assets/readme/section-4.svg" alt="Section 4 of 5" width="100%" height="80">

## 04 When you get stuck

| What you see | Try this first |
|:---|:---|
| **CarWash isn't in the renderer list** | Close Houdini, run the deploy command again, then open Houdini |
| **"ComfyUI rejected workflow"** | Read ComfyUI's reply in the Houdini console. A model name or node is usually missing |
| **A shape mismatch error** | Use `LTX23_video_vae_bf16`, not `taeltx2_3` |
| **Out of GPU memory** | Close other GPU apps. The model takes about 22 GB |
| **ComfyUI won't connect** | Check that it is running on `localhost:8188` |

**[More fixes](docs/guide.md#troubleshooting)** · **[Report a bug](https://github.com/JosephOIbrahim/CarWash/issues)**

<img src="assets/readme/section-5.svg" alt="Section 5 of 5" width="100%" height="80">

## 05 Reference

| Page | What it holds |
|:---|:---|
| **[Full guide](docs/guide.md)** | Design, model setup, known limits and tests |
| **[Release notes](https://github.com/JosephOIbrahim/CarWash/releases)** | What changed in v0.2.0 and v0.1.0 |

**One limit to know:** `carwash.json` records the seed you set. With deterministic mode off, the seed that was used is different.

<br>

### License

**Proprietary. All rights reserved.** © 2026 Joseph O. Ibrahim.

### Credits

SideFX for Houdini, Lightricks for LTX-2.3, Google for Gemma 3, and ComfyUI.
