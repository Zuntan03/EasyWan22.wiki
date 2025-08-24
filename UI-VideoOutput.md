<!-- Translated from `UI-動画出力.md`; keep this file in sync with the Japanese original. -->

## SizeType, Size

Select how to specify the video size in `Size`: either by area (`SquareSide`) or by long side length (`LongSide`).

- `SquareSide` specifies the area, which helps prevent VRAM shortages due to aspect ratio differences in post-processing with `Refiner`.
- `LongSide` lets you specify the long side length, which is intuitive, but may cause VRAM shortages when refining images close to square.
    - If you adjust for square images, non-square videos may become very small.

The video area affects VRAM usage quadratically. Please be careful of VRAM shortages.
Doubling the side length quadruples the area and VRAM usage.
Refer to `MegaPixels` just below for the amount of VRAM consumed.

However, video area also directly affects quality, so adjust while balancing with `Seconds` below.

## Seconds

Specify the approximate length of the generated video, typically `3~5` seconds. **Recommended value by the model is 5 seconds.**
If the video motion is slow, post-processing frame interpolation may increase playback speed by about `1.3x` and reduce the playback duration.

You can generate longer videos, but motion and other quality may decrease.
Video duration affects VRAM usage linearly: doubling the seconds doubles VRAM usage.

If you specify 10 seconds or more, it is rumored that the video may return to the start image.
However, this is not the intended use for the model, so quality and motion may be affected.

## BaseFrameRate

Set the base frame rate for the generated video.
If you plan to use post-processing frame interpolation to make it 4x (e.g., 60FPS), set this to `15` so playback speed remains unchanged before and after interpolation.

Note that this does not affect the speed of motion in the generated video—only the playback speed.

## NumFrames

The number of frames is automatically calculated from the seconds, but you can specify it directly if needed.
Specify as a multiple of 4 plus 1.

# FAQ

## How to increase video playback speed

If you plan to use post-processing frame interpolation with `60FPS x1.3 Speed`, set `BaseFrameRate` to `20`.
As playback speed increases, the video length and playback duration will be shorter.