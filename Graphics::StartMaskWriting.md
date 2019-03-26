
## ::StartMaskWriting
````
bool StartMaskWriting(bool isClear = true);
````
### 効果
マスクの書き込み開始を宣言する。
関数の呼び出し後、全ての描画がマスクに対して行われるようになる。

### 引数
**`isClear`**  
マスクをクリアするかのフラグ。`true`にするとクリアされます。

### 戻り値
成功したら`true`、次の場合は`false`を返す。
- 描画が開始されていない
- DirectXインターフェースが構築できていない

### 備考
- `Graphics::EndMaskWriting`を呼び出すまでマスクへの描画が続きます。
- 実際にマスクへ描画を行うには、`Graphics::StartDrawing`が呼び出されている必要があります。
- この関数の実行コストはほぼ無視できます。

