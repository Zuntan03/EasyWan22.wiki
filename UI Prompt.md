<!-- Translate -UI-プロンプト.md and update -UI-Prompt.md. -->
## Seed

This is the base value for randomness. If the input content (image, prompt, etc.) and `Seed` are the same, the same video will be generated.  
Even if the input content (image, prompt, etc.) is the same, different videos will be generated if the Seed is different.  
Specifying `-1` in `Randomize Each Time` will generate different videos with different `Seeds` each time, which is called seed gacha.  
Changing `実行する` (Execute) to `実行する(即時)` (Execute Immediately) will automatically continue seed gacha.

## SelectPrompts

Translates or extends the text entered in `TranslateInput`.


- `TranslateInput`: Adds the original text before translation to the prompt.  
Even if parts of the sentence are dropped during local translation, they can be handled through interpretation in prompt extension.
- `LocalTranslateEn`: Locally translates Japanese input prompts to English.
- `GoogleTranslateEn/Cn`: Translates Japanese input prompts to English/Chinese using Google Translate.
- `ImageToPrompt`: Generates prompts from the starting image. Use this when you want to reduce motion.
- `LocalExtendEn/Cn`: Prompt extension adds to the prompt based on the input using locally running Qwen.

Selecting multiple presets will concatenate them.
Both translation and prompt extension seem to work better in Chinese.

## RewritePrompt

Rewrites and replaces the entire prompt created by `SelectPrompts` using locally running Qwen.  
LoRA trigger words can be inserted using `RewriteInsert` if they are specified in `PositiveInput`.

## NegativePreset

You can select negative prompt presets in `NegativePreset`.  
Selecting multiple presets will concatenate them.

## PositiveInput

This is the input field for positive prompts. Japanese prompts are also supported. Reference: **[Prompt Guide](https://alidocs.dingtalk.com/note/preview?docKey=AJdl6JeGYdPKlke1)**  
Enter prompts that you want to use as-is, such as LoRA trigger words.

- Use `{a|b}` to randomly select either `a` or `b`.
- Text after `#` is treated as comments.
- LoRA loading using `<lora:lora_name:1>` notation is not supported.

## TranslateInput

Wildcards and comments do not work in `TranslateInput`.

## NegativePromptInput

You can input negative prompts in `NegativePromptInput`.

