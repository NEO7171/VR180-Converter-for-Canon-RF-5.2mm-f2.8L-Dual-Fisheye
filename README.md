# VR180 Converter for Canon RF 5.2mm f/2.8L Dual Fisheye

**DaVinci Resolve OpenFX · Windows x64 · v1.5 Beta** | [Русская версия](README-RU.md)

Turn footage from the **Canon RF 5.2mm f/2.8L Dual Fisheye** lens into stereoscopic VR180 video inside DaVinci Resolve. The plugin maps the two circular images into an 8192 × 4096 side-by-side frame with 4096 × 4096 pixels per eye. It supports automatic vertical alignment, manual adjustments for each eye and NVIDIA CUDA acceleration.

**Use VR180 Converter only in stage 2** to convert the intermediate file to VR180. In stage 1, develop and export the RAW footage without the plugin. We recommend **80–150 Mbps** for H.265 Main10 exports in both stages.

## Download and installation

1. Open **Releases → v1.5 Beta → Assets** and download **VR180-Converter-1.5-Windows-x64.zip**. The GitHub source archives contain documentation only.
2. Extract the entire ZIP, read the [license](LICENSE.txt) and close Resolve.
3. Run **Install.cmd** and approve the Windows administrator prompt. Restart Resolve and search for **VR180 Converter** under **OpenFX → VR / Stereo**.

For manual installation, copy the entire `CanonVR180.ofx.bundle` folder into `C:\Program Files\Common Files\OFX\Plugins\`. Keep only one copy. The installer backs up an older per-user installation from `%LOCALAPPDATA%\OFX\Plugins` to `%LOCALAPPDATA%\CanonVR180\Backups` after verifying the new binary. It leaves OFX_PLUGIN_PATH unchanged. To remove the system-wide installation, close Resolve and run **Uninstall.cmd**.

## Hardware and software

- Use **DaVinci Resolve Studio** for this [8K workflow](https://www.blackmagicdesign.com/products/davinciresolve). The installer uses the standard OpenFX directory across Resolve versions. Compatibility with every release has not been verified.
- For 8K, we recommend **NVIDIA GeForce RTX with 12 GB of VRAM or more**. The RTX 5070 12 GB is a reference configuration. Memory use varies with noise reduction, grading and other effects. This recommendation is not a measured minimum.
- The CUDA kernels target [compute capability 7.5 or higher](https://developer.nvidia.com/cuda/gpus). Resolve must be able to load the NVIDIA driver and CUDA 12 NVRTC library `nvrtc64_120_0.dll`. These are not bundled. A CPU processing path exists, but a CUDA failure can stop the render. AMD and Intel GPU acceleration is not supported by this build.
- If the effect does not appear, check the bundle location and Microsoft Visual C++ x64 runtime. If rendering fails, verify the CUDA dependencies and try a short clip without other effects. Hardware HEVC encoding has separate resolution and frame rate limits.

## Two-stage workflow

These settings assume full-width 8192 × 4320 Canon Cinema RAW footage with both fisheye circles intact. Keep square pixels and the original frame rate throughout, including fractional rates such as 59.94 fps.

| Setting | 1. Develop RAW | 2. Convert to VR180 |
| --- | --- | --- |
| Input | Canon CRM | Stage 1 HEVC file |
| Timeline and output | **8192 × 4320** | **8192 × 4096** |
| Scaling | Preserve the full frame | Center crop with no resizing |
| VR180 Converter | Off | One instance per clip |
| Recommended H.265 Main10 bitrate | 80–150 Mbps | 80–150 Mbps |

### 1. Develop the Canon RAW footage

1. Under **Project Settings → Master Settings**, choose **Custom → 8192 × 4320** and set the source frame rate. Keep Zoom at 1.000 and Position X/Y at zero. Disable stabilization and lens distortion correction.
2. In **Color → Camera RAW**, use Clip decoding, As Shot white balance and zero sharpening where available. Adjust exposure and apply the same grade to both eyes. For SDR, one option is DaVinci YRGB with a suitable input transform to Rec.709 Gamma 2.4.
3. If needed, reduce noise before compression. Start with two temporal frames, luma 5–10 and chroma 10–20. Add light spatial reduction only if necessary (luma 2–5, chroma 5–10). Check moving detail for smearing.
4. In **Deliver → Custom Export**, choose MP4 or QuickTime, **H.265 (HEVC) Main10** and 8192 × 4320. Try **Restrict to** between 80000 and 150000 Kb/s with hardware encoding if supported. Include audio.

We recommend 10-bit HEVC for the intermediate file to balance detail and storage. DNxHR HQX is an alternative if storage permits. Reopen the file and check both circles before continuing.

### 2. Convert the intermediate file to VR180

1. Import the exported HEVC file. Create a separate timeline, clear **Use Project Settings** and set **8192 × 4096**. Match output scaling to the timeline. Keep the existing color space and avoid applying the input transform twice.
2. Set **Image Scaling → Input Scaling → Mismatched resolution files → Center crop with no resizing**. This removes 112 rows from the top and bottom without scaling the width. Keep Zoom at 1.000 and Position X/Y at zero.
3. Apply **VR180 Converter** to each clip individually. The controls are in Russian. **Автокоррекция вертикали** analyzes the first processed frame and stores the vertical correction for that effect instance.
4. Under **Качество**, choose **Быстро — билинейная** for preview or **Финал — Lanczos** for finer edges at a higher render cost. Apply creative grading and light sharpening after conversion. Inspect at 100% for halos before sharpening further.
5. Export MP4, H.265 Main10, **8192 × 4096** at the original frame rate. Try 80000–150000 Kb/s if supported by your headset. Match color tags to the grade and check audio.

Test a few seconds of motion in your headset before rendering the entire timeline. Select **180° / 3D Side-by-Side** manually if needed. Check vertical alignment, smooth playback and detail in both eyes.

## License and independence

Free for personal and commercial video work under the [Freeware License](LICENSE.txt). No credit is required in your videos. Share the project link instead of redistributing the plugin. See the [OFX Support Library license](OFX-Support-LICENSE.txt).

This independent project is not affiliated with, endorsed by, sponsored by or officially supported by Canon Inc. or Blackmagic Design. Canon, EOS, DaVinci Resolve and other trademarks belong to their respective owners and identify compatible products.
