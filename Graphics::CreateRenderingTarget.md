

## ::CreateRenderingTarget
````
bool CreateRenderingTarget(RenderingTarget &rt, size_t w, size_t h);
````
### 効果
レンダリングターゲット(描画できるテクスチャ)を作成します。

### 引数
**`rt`**  
レンダリングターゲット。作成に成功すると、ここに書き込まれます。

**`w`**  
テクスチャの幅

**`h`**
テクスチャの高さ

### 戻り値
成功すると`true`、次の場合は`false`を返す。
- `w`または`h`が0
- DirectXインターフェースが構築できていない

### 備考
- この関数の実行コストは大きいため、ループ内での呼び出しはおすすめしません。

