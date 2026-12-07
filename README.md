# HappyWan 1080p Native Audio AI Video Studio: Shot Planning Playbook & Prompt Library

Welcome to the official technical documentation for [HappyWan](https://happywanai.org/), the flagship AI video workspace purpose-built for planning and generating 2–15 second clips with native audio sync at 1080p resolution. This playbook provides the authoritative workflow for shot planning, prompt engineering, and engine selection across HappyWan’s live inference engines: HappyHorse 1.0 and Wan 2.7.

## Core Workflow: From Text to 1080p Native Audio Video

HappyWan operates as a browser-based studio with three primary generation modes: text-to-video, image-to-video, and multi-reference shot planning. Each mode follows a consistent pipeline:

1. **Select Engine & Resolution** – Choose HappyHorse 1.0 for faster iteration or Wan 2.7 for higher fidelity. Output is always 720p or 1080p MP4.
2. **Define Clip Duration** – Set between 2–15 seconds. Native audio sync is automatically generated for all clips.
3. **Craft Prompt or Upload Reference** – Use text prompts, upload a starting image, or provide up to three reference frames for shot planning.
4. **Generate & Extract** – Run inference in the browser, then use built-in utilities like the [Video Frame Extractor](https://happywanai.org/video-frame-extractor) to isolate keyframes or the Video Compressor to optimize file size.

## Prompt Library for Shot Planning

Effective shot planning on HappyWan relies on structured prompts that describe motion, composition, and audio context. Below are three proven prompt templates, each optimized for a specific engine.

### Template 1: Cinematic Wide Shot (HappyHorse 1.0)

```
Cinematic wide shot of a coastal sunrise. Waves crash gently on black sand. A lone figure walks slowly along the shoreline. Warm golden light. Native audio: ocean ambience and distant seagulls. Duration: 10 seconds. 1080p.
```

### Template 2: Macro Product Close-Up (Wan 2.7)

```
Extreme close-up of a mechanical watch movement. Gears rotate in slow motion. Shallow depth of field. Soft studio lighting. Native audio: subtle mechanical ticking. Duration: 8 seconds. 1080p.
```

### Template 3: Multi-Reference Scene Transition (Wan 2.7)

```
Reference frame 1: a rainy city street at night. Reference frame 2: the same street at dawn. Generate a smooth 12-second transition where rain fades to sunlight. Native audio: rain fading into birdsong. 1080p.
```

## Specification Comparison: HappyHorse 1.0 vs. Wan 2.7

| Feature | HappyHorse 1.0 | Wan 2.7 |
|---|---|---|
| Primary Use | Fast prototyping, short clips | High-fidelity, complex scenes |
| Max Clip Duration | 15 seconds | 15 seconds |
| Output Resolution | 720p / 1080p MP4 | 720p / 1080p MP4 |
| Native Audio Sync | Yes | Yes |
| Multi-Reference Input | Up to 2 frames | Up to 3 frames |
| Inference Speed | Faster | Slower, higher quality |

## Built-In Browser Utilities

HappyWan includes three utilities that extend the video creation pipeline without leaving the browser:

- **Video Frame Extractor** – Export any frame from a generated clip as a high-res still image.
- **GIF to Video** – Convert animated GIFs into 1080p MP4 clips with native audio.
- **Video Compressor** – Reduce MP4 file size while preserving 1080p resolution.

## Pricing & Access

HappyWan operates on an upfront credit model. The [pricing page](https://happywanai.org/pricing) details two tiers:

- **Annual Plan** – $16 per month, billed annually (900 credits per month)
- **Monthly Plan** – $20 per month (900 credits per month)

Credits are consumed per generation based on resolution and duration. There is no hidden fee structure or pay-per-clip surcharge.

## About HappyWan

HappyWan is an independent, third-party AI video studio. It is not affiliated with Alibaba Group or Tongyi Lab. The platform is designed for content creators, video editors, and marketing teams who need rapid, high-quality shot planning and 1080p native audio video generation directly in the browser.

For media inquiries, technical partnerships, or creator access, contact: **press@happywanai.org**