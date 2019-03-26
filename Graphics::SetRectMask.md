
## ::SetRectMask
````
bool SetRectMask(const RectF& maskArea);
````
### 効果
指定された矩形領域のマスクを作成し、現在の描画に適用する。

### 引数
**`maskArea`**  
マスクする矩形領域

### 戻り値
成功すると`true`、次の場合は`false`を返す。
- 矩形領域の幅もしくは高さが0未満
- 描画が開始されていない
- DirectXインターフェースが構築できていない

### 備考
- この関数は`Graphics::StartDrawing`〜`Graphics::EndDrawing`の間で使える、マスクのヘルパー関数です。
- `Graphics::RemoveMask`が呼び出されるまでマスクが適用されます。

