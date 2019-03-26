
## ::SetMask
````
bool SetMask();
````
### 効果
マスクを適用します。

### 引数
なし

### 戻り値
成功したら`true`、DirectXインターフェースが構築できていないと`false`を返す。

### 備考
- `Graphics::RemoveMask`が呼び出されるまで、マスクが適用され続けます。

