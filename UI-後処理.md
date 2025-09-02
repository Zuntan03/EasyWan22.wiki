<!-- UI-後処理.md を英訳して UI-PostProcess.md を更新します。 -->
シードガチャで当たりを引いた動画を、後から品質向上する仕上げの後処理です。

**シードガチャ中にアップスケールやフレーム補間の後処理をするのは、とても非効率ですのでご注意ください。**  
サンプルは生成の再現目的で後処理が有効になっておりますので、参考にする際にはご注意ください。

## `PostProcess` と `LoadWebpVideo` による後処理の基本手順

1. `PostProcess` と `PostProcessSource` の `LoadWebpVideo` を無効にしてシードガチャで当たりを探す。
2. **当たりの `*.webp` を ComfyUI の余白部分にドラッグ＆ドロップしてワークフローとして開く。**
3. `PostProcessSource` の `LoadWebpVideo` を有効にして、`LoadWebpVideo` でもう一度 `*.webp` を開く。
4. `PostProcess` を有効にして `実行する`。
	- デフォルトでは Refiner とアップスケールとフレーム補間が有効になります。

## Refiner

リファイナは動画を拡大しつつ `LowNoise` で細部を仕上げます。

- `Steps` で書き換えのステップ数を指定します。
- `UseUpscaler` でアップスケーラで拡大してから書き換えます。有効推奨。
- `LongSide` で拡大後の動画のサイズを、長辺のピクセル数で指定します。  
  `a * 1.5` や `a * 2.0` で 1.5倍や 2倍にします。`1280` のように直接ピクセル数を指定することもできます。
- `AdditionalSeed` は通常のシードにこの値を加算して Refine します。
	- 通常の動画生成のシードガチャ当たりを `PostProcessSource` の `LoadWebpVideo` で読み込み、`AdditionalSeed` を `increment` にして `実行する（即時）` にすると、Refine 部分だけのシードガチャができます。
	- **Refiner のシードガチャで当たりを引けたら、Refiner の当たり動画を `LoadWebpVideo` で読み込み、`Refiner` を無効に戻すと、`Upscale` や `FrameInterpolation` を続けて適用できます。**

## Detailer

## Trim

`Trim(Start|End)Frames` で指定したフレーム数を(先頭|末尾)から切り取ります。

## ColorMatch

開始画像と動画の色を合わせます。

## ColorCorrect

動画の色を明るさ・コントラスト・彩度・ガンマ・色相・色寄せで調整します。

## RepeatFade

動画の先頭数フレームを切り取り、動画の末尾でクロスフェードします。  
ループ時のパキッとした切り替えが苦手な方向けです。  
クロスフェードの分、動画は短くなります。

`RepeatFadeFrames` でクロスフェードするフレーム数を指定します。

**動画をきれいにループする機能ではありません。**

## Upscale

2倍のサイズにアップスケールします。  
細かな齟齬はありつつも、平均点は向上しますので仕上げの後処理として利用推奨です。

## AddLabel

動画の上下に文字列を表示できます。日本語の利用が可能です。  
`AddLabelPreview` を有効にすると、動画を 2フレームだけに変更し、短時間でラベルの表示結果を確認できます。

## AppendVideo

事前に用意した動画を `PreviousWebpVideo` に設定し、後処理の動画を繋げます。

`TrimEndFrames` で前動画の末尾を切り取れます。  
前動画の `EndFrame` から動画を生成した場合に、重複するフレームを削除できます。  
付け足す後処理側の開始フレームを削除したい場合は、`TrimStartFrames` をご利用ください。

`AppendTiming` で動画を連結するタイミングを選択できます。

- `PreUpscale`: 動画を連結してからまとめてアップスケールしたい場合に利用します。
- `PreAddLabel`: ラベルを追加する前に連結します。両方の動画で同一のラベルを設定したい場合に利用します。
- `PreInterpolation`: フレーム補間の前で連結します。前動画でラベルを設定済みで、後処理で異なる内容のラベルを指定したい場合に利用します。

## FrameInterpolation

動画のフレーム間を補間して、滑らかにします。仕上げの後処理として利用推奨です。  
`60FPS`, `60FPS x1.3 Speed`, `30FPS` の3種類から選んでください。

通常は利用しませんが、`InterpolatedFrameRate` と `FrameInterporationMultiplier` で FPS やフレーム補間の乗数を直接指定することもできます。

# FAQ

## 後処理を有効にしても効果がない

後処理を有効にするには `Refiner`, `Upscale`, `VideoFrameInterpolation` などの各機能を有効にしつつ、一括で後処理の有効無効を切り替えられる `PostProcess` も有効にする必要があります。

ポストプロセスにはワークフロー右側に含まれる次の機能が含まれています（処理順）。  
`Refiner`, `Trim`, `ColorMatch`, `PointMosaic`, `AutoMosaic`, `MaskMosaic`, `ColorCorrect`, `RepeatFade`, `Upscale`, `AddLabel`, `AppendVideo`, `VideoFrameInterpolation`

