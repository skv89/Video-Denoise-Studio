# Video Denoise Studio 2.1.0

Clean up noisy videos on Windows. Compare the source with a denoised frame, try two filters side by side, then export a single file or a batch at the original size or a crop you choose.

Version 2.1 adds BasicVSR++ Denoise, FFTDNoiz Balanced, optional noise analysis for both FFTDNoiz filters and faster processing for compatible GPUs. It also fixes a timecode problem that could cause a completed export to fail validation.

## Download and run

1. Download the [Windows x64 portable ZIP](https://github.com/skv89/Video-Denoise-Studio/releases/tag/v2.1.0). Choose the portable ZIP under **Assets**. GitHub’s source archives contain the public documentation.
2. Extract the entire ZIP to a short, writable folder. Run `SKV89's_Video_Denoise_Studio.exe` inside **Video Denoise Studio**. Keep the supplied folders beside it. The EXE is unsigned. Check the ZIP against the SHA-256 in the release notes before running it.
3. Open a video in **Single file**. Start with **FFTDNoiz Balanced** for a fast CPU option or try **RVRT** if you have a compatible NVIDIA GPU.

FFmpeg, FFprobe, VapourSynth and the CPU filters are included. First use of a neural denoiser needs internet access, an NVIDIA GPU and a compatible driver. Studio downloads and checks about 2.42 GB of runtime and model files. BasicVSR++ needs an additional 39 MB. Studio keeps the files locally for future jobs.

V-BM3D, DFTTest2, MVTools and temporal NLMeans have offline CPU paths. Optional GPU components for supported filters download automatically on compatible systems (about 152 MB). Use **Tools → Dependencies** to check a filter or retry setup. Keep the original ZIP for offline repairs of bundled files.

For an upgrade, extract to a new folder and keep your previous installation, settings and outputs until you have checked the new version.

## Compare and denoise

1. Select your production denoiser. Turn on **Denoised preview** and seek to a frame. Drag the divider in **Compare with source** to check fine detail and grain.

   ![Denoised video on the left and source on the right at 200% zoom](screenshots/v2-frame-preview.png)

2. Switch to **Compare denoisers** to try a second filter or another strength. The production setting stays on the left. The examples show the 2.0 interface.

   ![RVRT and V-BM3D applied to the same frame](screenshots/v2-compare-denoisers.png)

3. Use **Analyze previews…** to compare flat-area noise and edge contrast. Check motion and texture with **Export comparison samples…**, which saves two video-only clips of up to 32 frames from the playhead.
4. Use **Crop…** to remove borders. Choose the format and the source tracks to keep. Select **Process single file** or **Add to batch**. When processing finishes, **Open output folder** locates the completed files. Select the arrow beside **Clear log** for the export reports.

## Which filter should I use?

| Goal | Options |
| --- | --- |
| Try a neural denoiser at the source size | RVRT, BasicVSR++ Denoise or FastDVDnet |
| Adjust noise reduction for each file | FFTDNoiz Balanced or FFTDNoiz |
| Try motion-aware filtering or matching | V-BM3D, MVTools or temporal NLMeans |
| Explore other CPU filters | DFTTest2, ATADenoise or Vaguedenoiser |

**Denoised amount** starts at 100%. Lower it to blend some original picture back in. This control is separate from the filter’s noise level.

Both FFTDNoiz filters start in **Manual** mode. **Analyze and suggest** lets you review the estimate before applying it. **Automatic per file** looks for flat areas after cropping and uses one strength for the entire file. Check the fallback sigma before running a batch. If Studio cannot get a reliable estimate it will use that value.

## GPU processing and timing

- **RVRT** has an **Accelerated · eager** option for a fast start on supported GPUs. For longer jobs, try **Accelerated · compiled**. Use **Check GPU code…** to see which operations and saved graphs are available. A first compilation can take several minutes. The graph dialog offers alternatives when an exact match is unavailable.
- Studio checks the physical GPU, runtime, model and processing size before loading a graph. Even two cards of the same model need separate graphs. On a new computer, expect to compile once for each model size you save. Reusable GPU operations can still run without a complete graph. Switching encoders alone lets you keep the same model graph.
- At **3840 × 2160** with a 32-frame window, use **Accelerated · eager** on supported hardware. It keeps the full temporal window and uses the bundled GPU operations. Studio has no verified full model graph for that setting within the tested memory budget. Check GPU memory before a long export.
- **BasicVSR++** starts in **Automatic**. **Accelerated mixed (TF32)** is optional. Compare a moving scene before choosing a reduced-precision mode for a batch. GPU reuse during an export can use more video memory.
- To compare speed on your own hardware, use a representative clip and keep the crop, encoder and quality fixed. Run one export at a time, change one processing setting and save each result under a different name. In **Batch**, compare **Recent fps** once the encoder has warmed up. This reading can fluctuate. **Processing fps** covers frame preparation through delivery to the encoder. **Total export fps** also includes setup and final validation.
- On eligible H.264 inputs, Studio can prepare upcoming frames on the CPU while the GPU denoises the current window. GPU encoding remains available. Studio can also prepare the next group of frames while denoising a 4:4:4 FFV1 file. The benefit depends on the source format and available memory.

Open **Settings & speed guide…** under RVRT to see the settings used for each measurement.

![RVRT settings and measured speed in Video Denoise Studio 2.1](screenshots/v21-rvrt-guide.png)

If Studio needs a graph, you can choose whether to prepare one for future exports or start this job in eager mode.

![RVRT graph choices before the export starts](screenshots/v21-rvrt-graph.png)

## Output and source timing

Choose FFV1, HEVC, AV1, H.264, ProRes or DNxHR. Supported neural exports can deliver pictures directly to NVIDIA NVENC for HEVC and AV1. FFV1 and ProRes use CPU encoding. NVENC needs even dimensions. To keep an odd width such as 1867 × 1440, choose source-aware FFV1 for a 4:4:4 source or ProRes 4444 XQ. To use NVENC, choose an even crop and check the edges in the preview.

**Batch** checks each file before it starts encoding. With **Add files** or **Add folder**, a file that cannot use the requested output settings may switch to a slower software encoder or to FFV1 in MKV. Check **Effective settings** for the encoder each row will use. To keep a specific encoder, configure the file under **Single file** and select **Add to batch**. Studio will flag an incompatible choice on that row so you can correct it.

Select the audio, subtitles, chapters, attachments, data and metadata your output container supports. **Metadata** keeps the camera label and can preserve continuous timecode in MOV or MP4. Select **Data** to copy an existing timecode track to MOV. MP4 recreates and checks one continuous entry. Choose MOV for multiple entries. Clear both options to omit timecode. A video without audio can still carry timecode.

The first picture may start after the first sound. Studio checks the actual picture times and ending for neural exports, so a small change in the frame rate shown by a container does not by itself cause a failure.

## Licenses and sources

[RVRT](https://github.com/JingyunLiang/RVRT#license) and [vs-rvrt](https://github.com/Lyra-Vhess/vs-rvrt/blob/main/LICENSE) are for noncommercial use under CC BY-NC 4.0. See the [BasicVSR++ project](https://github.com/ckkelvinchan/BasicVSR_PlusPlus) and the [FastDVDnet project](https://github.com/m-tassano/fastdvdnet) for model information. The code license for a model does not automatically cover redistribution of its trained weights.

The portable download includes third-party notices and source information under `licenses`. See `licenses/THIRD-PARTY-SOURCES.md`, `licenses/FFMPEG-SOURCE-INDEX.md` and `licenses/corresponding-source`. Editable source and instructions for the separate VapourSynth filter helper are in `helpers/classical`.
