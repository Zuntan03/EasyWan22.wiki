# UI Preset

You can use LoRA and trigger prompts simply by selecting presets.

## PresetStrenght-(High|Low)

You can adjust the strength of LoRA used by the preset.

## * Presets

Use the enabled presets.  
When using multiple presets, you may need to weaken the `PresetStrenght-(High|Low)` setting.

# FAQ

## Loading preset samples as workflows results in errors

Preset samples are generated with workflows from that time, so various modules may be outdated.

Use them only as reference for start images and prompts, and generate with `Easy/00-I2v_ImageToVideo.json` etc.  
However, workflows under `Easy/` are forcibly updated to the latest version by `Update.bat`, so save them with a different name using the top-left menu `File` - `Save As` before using them.