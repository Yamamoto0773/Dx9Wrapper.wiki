
## ::create
````
bool create(
  void * hInstance,
  const dx9::Size & size,
  const wchar_t* title,
  bool isFull
)
````
### 効果
ウィンドウを生成する

### 引数
**`hInstance`**  
ウィンドウハンドル。`WinMain`の引数に渡された値を指定して下さい。

**`size`**  
クライアント領域(実際に描画される領域)のサイズ。単位はピクセル。

**`title`**  
ウィンドウタイトル。ウィンドウ上部のタイトルバーに表示される文字列を指定します。

**`isFull`**  
フルスクリーンにするかのフラグ。`true`でフルスクリーン、`false`でウィンドウモードになります。

### 戻り値
生成に成功すると`true`、失敗した場合は`false`を返す。

