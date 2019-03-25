
## ::ClearRenderingTarget
````
bool ClearRenderingTarget();
````
### 効果
現在の描画対象をクリアする。

### 引数
なし

### 戻り値
クリアに成功すると`true`、DirectXインターフェースが構築できていないと`false`を返します。

### 備考
クリア色は`Graphics::SetClearColor`を使って設定できます。

描画中(`Graphics::StartDrawing`と`Graphics::EndDrawing`の間)でも、そうでなくても、この関数を呼び出すことができます。
デバイスロストしている状態で描画中にこの関数を呼び出すと、クリアはされますが`false`が返ります。

