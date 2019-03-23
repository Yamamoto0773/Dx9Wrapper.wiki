`Window`クラスはウィンドウの生成と管理を行います。

## コンストラクタ
````
Window() ...(1)
Window(
  void * hInstance,
  const dx9::Size & size,
  const wchar_t* title,
  bool isFull
) ...(2)
````
#### 概要
1. デフォルトコンストラクタ
2. インスタンス化と同時にウィンドウを生成する

#### 引数
**`hInstance`**  
ウィンドウハンドル。`WinMain`の引数に渡された値を指定して下さい。

**`size`**  
クライアント領域(実際に描画される領域)のサイズ。単位はピクセル。

**`title`**  
ウィンドウタイトル。ウィンドウ上部のタイトルバーに表示される文字列を指定します。

**`isFull`**  
フルスクリーンにするかのフラグ。`true`でフルスクリーン、`false`でウィンドウモードになります。

#### 備考
ウィンドウの生成に成功すると自動的にウィンドウが出現します。

## ::create
````
bool create(
  void * hInstance,
  const dx9::Size & size,
  const wchar_t* title,
  bool isFull
)
````
#### 概要
ウィンドウを生成します

#### 引数
[コンストラクタの引数](https://github.com/Yamamoto0773/Dx9Wrapper/wiki/Window#%E5%BC%95%E6%95%B0)を参照して下さい。