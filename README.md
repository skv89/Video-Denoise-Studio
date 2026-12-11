# Video Denoise Studio 2.0.0

Video Denoise Studio is a portable Windows app for cleaning up video noise. Preview the effect on any frame, compare two denoisers on the same picture, and export a single clip or a batch. Version 2.0.0 adds RVRT (Recurrent Video Restoration Transformer), which is by far the highest quality denoiser I have ever tested and is likely the highest quality video denoiser in existence.

## Download and run

Download the **Windows x64 Portable ZIP** from [Releases](https://github.com/skv89/Video-Denoise-Studio/releases). Extract it to a short, writable path and run `SKV89's_Video_Denoise_Studio.exe` inside the extracted folder. Keep the supplied runtime folders beside the EXE. The unsigned executable may trigger a Windows reputation prompt. The release notes give the SHA-256 checksum for the ZIP.

The ZIP includes FFmpeg, FFprobe, VapourSynth and their denoisers. The first time you use RVRT or FastDVDnet, Studio downloads and verifies their shared GPU runtime and model files (about 2.42 GB), installs them in the portable folder, and continues your preview or export. Later runs reuse the local files. The two neural denoisers require a compatible NVIDIA GPU and driver. **Tools → Dependencies** can check or repair a selected denoiser or all nine. Keep your original ZIP for offline repair of bundled components.

If you are upgrading from an earlier release, extract v2.0.0 into a new folder. Keep the previous installation and any existing settings and outputs.

V-BM3D, DFTTest2, MVTools and temporal NLMeans include offline CPU filters. On an NVIDIA system, the first use of a filter with optional GPU acceleration downloads about 152 MB from the publishers. If the network is unavailable, the CPU filters can continue the job. To retry the optional download, use **Tools → Dependencies**.

## Compare and denoise

1. Open a video in **Single file** and select a production denoiser.
2. Turn on **Denoised preview**, seek to a frame, and use **Compare with source**. Use **Compare denoisers** to try a second filter or strength on the same frame.

   ![RVRT denoised on the left and the original trailer on the right, frame 1975 at 200% zoom](screenshots/v2-frame-preview.png)

   ![RVRT on the left and V-BM3D on the right, both at noise level 20 on the same trailer frame](screenshots/v2-compare-denoisers.png)

3. Open **Analyze previews…** to compare flat-area noise and edge contrast. The dialog includes optional checks for nearby-frame artifacts and banding. Use playback and visual inspection to judge grain, detail, and motion.

4. Use **Crop…** to remove borders before denoising. In comparison mode you can save a PNG preview or export short matching video samples.
5. Choose the output format and tracks to retain. Click **Process single file** or add jobs to **Batch**. Both tabs report **Processing fps** and **Total export fps** while exporting and at completion. Total export fps includes preparation and, at completion, final validation. A Batch summary shows the result for each file. Use **Open output folder** from the completion dialog to find successful exports. For export reports, use the arrow beside **Clear log** and choose **Open logs folder**.

## Denoisers

| Backend | Choices |
| --- | --- |
| FFmpeg | ATADenoise, FFTDNoiz, and spatial wavelet Vaguedenoiser |
| VapourSynth | V-BM3D, DFTTest2, MVTools, and temporal NLMeans |
| NVIDIA CUDA | FastDVDnet and RVRT |

RVRT’s **Check GPU code…** panel reports sampler availability and saved graph information for the current configuration. **Eager + fused** starts without compiling the full export graph and is a good place to start for short clips. The compiled modes can improve throughput on longer clips. A matching saved graph can reduce startup time. RVRT is supplied for noncommercial use under CC BY-NC 4.0. [RVRT model and license](https://github.com/JingyunLiang/RVRT)

Studio automatically hands RVRT output frames directly to NVIDIA NVENC for supported HEVC and AV1 exports. Supported inputs can also use NVIDIA hardware decoding. Other combinations use the compatible path automatically. FFV1 and ProRes use CPU encoding.

## Output

Choose FFV1, HEVC, AV1, H.264, ProRes, or DNxHR with format and hardware options appropriate to your source. Studio works at the source resolution and timing, with optional cropping to remove unwanted borders. Supported audio, subtitle, attachment, chapter, and metadata tracks can be retained where the output container supports them.

For neural exports, Studio checks picture timestamps, frame count, and when the final picture ends. An MKV can report a slightly different nominal frame rate from the source while preserving the actual timeline. Studio accepts those exports when their timing checks pass.

The download includes FFmpeg and FFprobe 9.1, VapourSynth, and their runtime components. License texts and notices are in the `licenses` folder.
