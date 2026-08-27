# Video Denoise Studio 1.2.0

Portable Windows desktop application dedicated to temporal video denoising,
interactive original/denoised frame comparison, and sequential batch
processing.

## Download

[**Download VideoDenoiseStudio.exe**](https://github.com/skv89/Video-Denoise-Studio/releases/download/v1.2.0/VideoDenoiseStudio.exe)

SHA-256:
`C9F9BFC6D2909DA5E6B307EA58A9FF44BC6FB9464172BB4FAD1A0F6D5794538D`

The executable is portable and unsigned, so Windows may show a reputation
warning on first launch.

## Screenshots

### Denoised frame preview

![Video Denoise Studio frame preview](screenshots/frame-preview.png)

### Six available denoisers

![Video Denoise Studio denoiser selection](screenshots/denoiser-selection.png)

## Highlights

- Seek anywhere on the source timeline and automatically render the selected
  frame with the chosen Strength and temporal radius.
- Hold the left mouse button for Original, release for Denoised, drag to pan,
  and use the mouse wheel to zoom.
- Choose FFmpeg FFTDNOIZ or ATADENOISE and VapourSynth V-BM3D, DFTTest2,
  MVTools, or temporal NLMeans.
- Process one video interactively or queue up to 99 videos for sequential batch
  processing with automatic preflight and a visible run log.
- Preserve selected audio, subtitle, attachment, chapter, and metadata tracks
  with codec-aware output controls.

## Runtime tools

The app invokes external FFmpeg, FFprobe, VapourSynth, VSPipe, and matching
denoiser plugins configured through **Tools…**. Optional NVIDIA components are
used automatically after capability testing.

Media processing stays local. The app does not upload source videos.

This public repository is a binary-only distribution. Application source,
tests, workflows, and build files are not published.
