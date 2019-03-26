
## ::IsDrawable
````
bool IsDrawable();
````
### 効果
現在描画できるかを返す。

### 引数
なし

### 戻り値
描画できるなら`true`、そうでないなら`false`を返す

### 備考
戻り値が`true`になる条件は、次の全てを満たしたときです。
- DirectXのインターフェースが構築できている
- デバイスがロストしていない
- `Graphics::StartDrawing`が呼ばれている

