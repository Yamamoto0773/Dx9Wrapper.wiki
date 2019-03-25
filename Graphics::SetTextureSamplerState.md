
## ::SetTextureSamplerState
````
void SetTextureSamplerState(TextureFilter mode);
````
### 効果
テクスチャを拡大や縮小して描画するときの補間方法を設定する。

### 引数
**`mode`**  
テクスチャの補間方法

### 戻り値
なし

### 備考
- 初期設定では、`TextureFilter::LINEAR`が設定されています。
- ここで設定されるテクスチャの補間方法は、画像だけでなくフォントの描画にも使われるものです。

