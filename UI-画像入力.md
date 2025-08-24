<!-- UI-画像入力.md を英訳して UI-ImageInput.md を更新します。 -->

## StartImage

- 動画の開始画像を読み込みます。

## SwapStartEnd

- 画像の開始と終了を入れ替えます。  
	- 終了画像を指定せずに入れ替えると、開始画像を過去に遡った動画を生成します。

## EndImage

- `UseEndImage` を有効にして、動画の終了画像を読み込みます。  
	- 現状の `FastMix` では品質確保のために重めの処理になっています。

## LoadImageFrom

- `LoadImageFromFolderPath` を有効にすると、`StartImage` の代わりにフォルダ内の画像を読み込みます。
	- `LoadImageFolderPath` で画像を読み込むフォルダパスを指定します。
		- 絶対パスも利用できます。パス区切りは `/` 安定らしい。
	- `FileIndex` を `randomize` にすると、フォルダ内の画像をランダムに読み込みます。
	- `FileIndex` を `0` と `increment` にすると、フォルダ内の画像を前から順番にに読み込みます。

# FAQ

## 過去に遡る動画を生成する

- `StartImage` を設定して、`SwapStartEnd` を有効にして生成します。
	- `EndImage` は設定しません。
