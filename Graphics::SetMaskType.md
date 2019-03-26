
## ::SetMaskType
````
void SetMaskType(MaskType type = MaskType::DrawableMask);
````
### 効果
マスクの種類を設定する

### 引数
**`type`**  
マスクの種類。`MaskType`列挙体で指定します。  
`MaskType::Drawable` ...マスクに描画したところが、描かれる部分になる  
`MaskType::NotDrawable` ...マスクに描画したところが、描かれない部分になる

### 戻り値
なし

### 備考
- マスクの適用中でも、この関数を呼び出してマスクの種類を変更できます
