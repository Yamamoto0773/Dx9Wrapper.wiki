
## ::SetRenderingTarget
````
bool SetRenderingTarget(const RenderingTarget &rt);
````
### 効果
描画先を`rt`に設定する

### 引数
**`rt`**  
描画対象にするレンダリングターゲット

### 戻り値
成功すると`true`、次の場合は`false`を返す。
- `rt`が無効なものである
- DirectXインターフェースが構築できていない

