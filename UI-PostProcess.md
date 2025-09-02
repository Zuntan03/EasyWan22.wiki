<!-- UI-後処理.md を英訳して UI-PostProcess.md を更新します。 -->
<!-- UI-PostProcess.md is an English translation of UI-後処理.md -->

This is post-processing for improving the quality of videos that hit the jackpot during seed gacha afterwards.

**Please note that performing post-processing such as upscaling and frame interpolation during seed gacha is very inefficient.**  
The samples have post-processing enabled for generation reproduction purposes, so please be careful when using them as reference.

## Basic procedure for post-processing with `PostProcess` and `LoadWebpVideo`

1. Disable `PostProcess` and `LoadWebpVideo` in `PostProcessSource` and search for hits with seed gacha.
2. **Drag and drop the hit `*.webp` file to the blank area of ComfyUI to open it as a workflow.**
3. Enable `LoadWebpVideo` in `PostProcessSource` and open the `*.webp` file again with `LoadWebpVideo`.
4. Enable `PostProcess` and `Execute`.
	- By default, Refiner, upscaling, and frame interpolation are enabled.

## Refiner

The refiner enlarges the video while finishing details with `LowNoise`.

- `Steps` specifies the number of rewrite steps.
- `UseUpscaler` enlarges with an upscaler before rewriting. Recommended to enable.
- `LongSide` specifies the size of the enlarged video by the number of pixels on the long side.  
  Use `a * 1.5` or `a * 2.0` to make it 1.5x or 2x larger. You can also specify the pixel count directly like `1280`.
- `AdditionalSeed` adds this value to the normal seed for refinement.
	- Load the seed gacha hit from normal video generation with `LoadWebpVideo` in `PostProcessSource`, set `AdditionalSeed` to `increment`, and `Execute (Immediate)` to perform seed gacha for only the Refine part.
	- **When you hit the jackpot with Refiner's seed gacha, load the Refiner's hit video with `LoadWebpVideo` and disable `Refiner` again to continue applying `Upscale` and `FrameInterpolation`.**

## Detailer

## Trim

`Trim(Start|End)Frames` cuts the specified number of frames from the (beginning|end).

## ColorMatch

Matches the colors of the start image and video.

## ColorCorrect

Adjusts video colors with brightness, contrast, saturation, gamma, hue, and color shift.

## RepeatFade

Cuts the first few frames of the video and cross-fades them at the end of the video.  
This is for those who don't like the sharp switching when looping.  
The video becomes shorter by the amount of cross-fade.

`RepeatFadeFrames` specifies the number of frames to cross-fade.

**This is not a function to make videos loop cleanly.**

## Upscale

Upscales to 2x size.  
While there are minor discrepancies, the average quality improves, so it's recommended for finishing post-processing.

## AddLabel

Can display text strings at the top and bottom of the video. Japanese text is supported.  
When `AddLabelPreview` is enabled, the video is changed to only 2 frames, allowing you to quickly check the label display results.

## AppendVideo

Set a pre-prepared video to `PreviousWebpVideo` and concatenate the post-processed video.

`TrimEndFrames` can cut the end of the previous video.  
When generating a video from the `EndFrame` of the previous video, duplicate frames can be removed.  
If you want to remove the starting frame of the appended post-processing side, use `TrimStartFrames`.

`AppendTiming` allows you to select the timing for video concatenation.

- `PreUpscale`: Use when you want to concatenate videos and then upscale them together.
- `PreAddLabel`: Concatenate before adding labels. Use when you want to set the same label for both videos.
- `PreInterpolation`: Concatenate before frame interpolation. Use when the previous video already has labels set and you want to specify different label content in post-processing.

## FrameInterpolation

Interpolates between video frames to make them smoother. Recommended for finishing post-processing.  
Choose from three types: `60FPS`, `60FPS x1.3 Speed`, `30FPS`.

While not normally used, you can also directly specify FPS and frame interpolation multiplier with `InterpolatedFrameRate` and `FrameInterporationMultiplier`.

# FAQ

## Post-processing has no effect even when enabled

To enable post-processing, you need to enable each function such as `Refiner`, `Upscale`, `VideoFrameInterpolation`, and also enable `PostProcess` which can toggle all post-processing on/off at once.

Post-processing includes the following functions on the right side of the workflow (in processing order):  
`Refiner`, `Trim`, `ColorMatch`, `PointMosaic`, `AutoMosaic`, `MaskMosaic`, `ColorCorrect`, `RepeatFade`, `Upscale`, `AddLabel`, `AppendVideo`, `VideoFrameInterpolation`
