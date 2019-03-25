`Graphic`クラスは、DirectXインターフェースの管理と描画に関する設定を提供します。
`Singleton`クラスを継承しているため、メンバ関数にアクセスする前に`GetInstance`を使ってインスタンスを取得して下さい。

## ::Create
```
bool Create(
  const WindowPimpl* const window,
  Size size,
  MultiSampleLv level = MultiSampleLv::_4SAMPLES
);
```
### 効果
DirectXインターフェースを構築し、描画ができる状態にする。
### 引数
**`window`**  
描画対象のウィンドウの情報。`Window::getDetail`で取得できます。

**`size`**  
描画する矩形領域のピクセル数。現在のウィンドウの大きさ(クライアント領域のピクセル数)と異なる場合、同じ大きさになるように描画結果が拡大縮小されます。フルスクリーン時、この引数は無視されます。ウィンドウモード時に`(0, 0)`を指定すると、現在のウィンドウと同じ大きさになります。

**`level`**  
ウィンドウ全体に適用されるアンチエイリアシングの強度。`MultiSampleLv`列挙体を使って指定します。数字が大きくなるほど効果が大きくなりますが、その分処理も重くなります。指定されたレベルのアンチエイリアシングにデバイスが対応していない場合は、そのデバイスが対応できる最大レベルのものが適用されます。

### 戻り値
構築に成功したら`true`、失敗したら`false`

### 備考
- この関数が失敗している状態では、テクスチャやフォントの生成、描画などの関数が全て失敗します。
- この関数が成功しているかは`Graphic::isReady`を使って調べることもできます。


## ::StartDrawing
````
bool StartDrawing(
  bool isClear = true
);
````
### 効果
描画開始を宣言する。

### 引数
**`isClear`**  
前回の描画結果をクリアするかのフラグ。`false`にすると、前回の描画結果に重ねて描画を行います。

### 戻り値
描画が開始できる場合、`true`を返します。次の場合には、`false`を返します。
- DirectXインターフェースが構築できていない
- デバイスがロストしている(フルスクリーンモードでウィンドウを切り替えたときなどに発生します)

### 備考
- この関数の実行コストは大きいため、1フレームの描画を始めるときに1回だけ呼び出して下さい。
- デバイスがロストしたときは、この関数を呼び出すタイミングで復帰が試みられます。


## ::EndDrawing
````
bool EndDrawing();
````
### 効果
描画終了を宣言し、描画結果を画面に表示する。

### 引数
なし

### 戻り値
成功したら`true`。次の場合は`false`を返します。
- 描画が開始していない
- DirectXインターフェースが構築できていない
- デバイスロストを検知した

### 備考
- この関数の実行コストは大きいため、1フレームの描画が終わるときに1回だけ呼び出して下さい。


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
クリア色は`Graphic::SetClearColor`を使って設定できます。

描画中(`Graphic::StartDrawing`と`Graphic::EndDrawing`の間)でも、そうでなくても、この関数を呼び出すことができます。
デバイスロストしている状態で描画中にこの関数を呼び出すと、クリアはされますが`false`が返ります。


## ::SetClearColor
````
void SetClearColor(const Color& color);
````
### 効果
描画クリア時に使う色を設定する。

### 引数
**`color`**  
クリア色

### 戻り値
なし

### 備考
デフォルトのクリア色は白(0xffffff)です。


## ::SetBlendMode
````
void SetBlendMode(BLENDMODE mode);
````
### 効果
ブレンドモードを設定する。
### 引数
**`mode`**  
ブレンドモード。`BLENDMODE`列挙体を使って設定します。通常合成か加算合成のどちらかを選択できます。

### 戻り値
なし


## ::SetTextureSamplerState
````
void SetTextureSamplerState(TextureFilter mode);
````
### 効果
テクスチャを拡大や縮小して描画するときの補間方法を設定する。

### 引数
**`mode`**  
テクスチャの補間方法

### 戻り値
なし

### 備考
- 初期設定では、`TextureFilter::LINEAR`が設定されています。
- ここで設定されるテクスチャの補間方法は、画像だけでなくフォントの描画にも使われるものです。


## ::DrawLine
````
bool DrawLine(
  const PointF& begin,
  const PointF& end,
  const Color & color,
  float         lineWidth = 1.0f
); ...(1)

bool DrawLine(
  float         begin_x,
  float         begin_y,
  float         end_x,
  float         end_y,
  const Color & color,
  float         lineWidth = 1.0f
); ...(2)
````
### 効果
(1) (2) 線を描画する

### 引数
(1)  
**`begin`**  
始点の座標

**`end`**  
終点の座標

(2)  
**`begin_x`**  
始点のx座標

**`begin_y`**  
終点のy座標

**`end_x`**  
終点のx座標

**`end_y`**  
終点のy座標

(1)(2)  
**`color`**  
線の色

**`lineWidth`**  
線の太さ

### 戻り値
描画に成功すると`true`、次の場合は`false`を返す。
- `lineWidth`が`0.0`未満
- 描画が開始されていない
- DirectXインターフェースが構築できていない


## ::DrawRect
````
bool DrawRect(
  const RectF & rect, 
  const Color & color
); ...(1)

bool DrawRect(
  const PointF & topLeft,
  const PointF & bottomRight, 
  const Color &  color
); ...(2)

bool DrawRect(
  float x, float y, float w, float h, 
  const Color & color
); ...(3)
````
### 効果
塗りつぶし四角形を描画する  

### 引数
(1)  
**`rect`**  
塗りつぶす矩形領域の位置

(2)  
**`topLeft`**  
矩形領域の左上座標

**`bottomRight`**   
矩形領域の右下座標

(3)  
**`x`**  
矩形領域の左上x座標

**`y`**  
矩形領域の左上y座標

**`w`**  
矩形領域の幅

**`h`**  
矩形領域の高さ

(1) (2) (3)  
**`color`**  
塗りつぶし色

### 戻り値
描画に成功すると`true`、次の場合は`false`を返す。
- 矩形領域の幅もしくは高さが0未満
- 描画が開始されていない
- DirectXインターフェースが構築できていない


## ::DrawRectFrame
````
bool DrawRectFrame(
  const RectF&  rect, 
  const Color & color, 
  float         lineWidth = 1.0f
); ... (1)

bool DrawRectFrame(
  const PointF& topLeft, 
  const PointF& bottomRight, 
  const Color & color, 
  float         lineWidth = 1.0f
); ... (2)

bool DrawRectFrame(
  float x, float y, float w, float h, 
  const Color & color, float lineWidth = 1.0f
); ... (3)
````
### 効果
矩形領域の枠線を描画する。

### 引数
(1)  
**`rect`**  
塗りつぶす矩形領域の位置

(2)  
**`topLeft`**  
矩形領域の左上座標

**`bottomRight`**   
矩形領域の右下座標

(3)  
**`x`**  
矩形領域の左上x座標

**`y`**  
矩形領域の左上y座標

**`w`**  
矩形領域の幅

**`h`**  
矩形領域の高さ

(1) (2) (3)  
**`color`**  
塗りつぶし色

**`lineWidth`**  
枠線の幅

### 戻り値
描画に成功すると`true`、次の場合は`false`を返す。
- `lineWidth`が0未満
- 矩形領域の幅もしくは高さが0未満
- 描画が開始されていない
- DirectXインターフェースが構築できていない


### 備考
枠線は、矩形領域の輪郭の内側に描画されます。


## ::DrawCircle
````
bool DrawCircle(
  float x, float y, float w, float h, 
  const Color & color
); ...(1)
		
bool DrawCircle(
  const RectF& rectArea, 
  const Color & color
); ...(2)
````
### 効果
塗りつぶし円を描画する。

### 引数
(1)  
**`x`**  
円の中心のx座標

**`y`**  
円の中心のy座標

**`w`**  
円の幅

**`h`**  
円の高さ

(2)  
**`rectArea`**  
円がぴったり収まる矩形領域の座標

(1) (2)  
**`color`**  
塗りつぶし色

### 戻り値
描画に成功すると`true`、次の場合は`false`を返す。
- 円の幅もしくは高さが0未満
- 描画が開始されていない
- DirectXインターフェースが構築できていない


## ::DrawCircleFrame (experimental)
````
bool DrawCircleFrame(
  float x, float y, float w, float h, 
  const Color & color, float lineWidth = 1.0f
); ...(1)
	
bool DrawCircleFrame(
  const RectF& rectArea, 
  const Color & color, 
  float lineWidth = 1.0f
); ...(2)
````
### 効果
円の枠線を描画します

### 引数
(1)  
**`x`**  
円の中心のx座標

**`y`**  
円の中心のy座標

**`w`**  
円の幅

**`h`**  
円の高さ

(2)  
**`rectArea`**  
円がぴったり収まる矩形領域の座標

(1) (2)  
**`color`**  
塗りつぶし色

**`lineWidth`**  
枠線の幅

### 戻り値
描画に成功すると`true`、次の場合は`false`を返す。
- `lineWidth`が0未満
- 円の幅もしくは高さが0未満
- 描画が開始されていない
- DirectXインターフェースが構築できていない


### 備考
枠線は円の輪郭の内側に描画されます。
楕円の枠線を描くとゆがみます。experimentalなので。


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
- `Graphic::EndMaskWriting`を呼び出すまでマスクへの描画が続きます。
- 実際にマスクへ描画を行うには、`Graphic::StartDrawing`が呼び出されている必要があります。
- この関数の実行コストはほぼ無視できます。


## ::EndMaskWriting
````
bool EndMaskWriting();
````
### 効果
マスクの書き込み終了を宣言する。

### 引数
なし

### 戻り値
成功したら`true`、DirectXインターフェースが構築できていないと`false`を返す。


### 備考
この関数の実行コストはほぼ無視できます。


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
- `Graphic::RemoveMask`が呼び出されるまで、マスクが適用され続けます。



## ::RemoveMask();
````
bool RemoveMask();
````
### 効果
マスクを解除します。

### 引数
なし

### 戻り値
成功したら`true`、DirectXインターフェースが構築できていないと`false`を返す。


## ::ClearMask()
````
void ClearMask();
````
### 効果
マスクをクリアして初期状態にします。

### 引数
なし

### 戻り値
なし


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

## ::GetMaskType
````
MaskType GetMaskType();
````
### 効果
現在のマスクの種類を取得する

### 引数
なし

### 戻り値
マスクの種類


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
- この関数は`Graphic::StartDrawing`〜`Graphic::EndDrawing`の間で使える、マスクのヘルパー関数です。
- `Graphic::RemoveMask`が呼び出されるまでマスクが適用されます。



## ::SetCircleMask
````
bool SetCircleMask(const RectF& maskArea); ...(1)		
bool SetCircleMask(float x, float y, float w, float h); ...(2)
````
### 効果
指定された円形領域のマスクを作成し、現在の描画に適用する。

### 引数
(1)  
**`maskArea`**  
円がぴったり収まる矩形領域

(2)  
**`x`**  
円の中心のx座標

**`y`**  
円の中心のy座標

**`w`**  
円の幅

**`h`**  
円の高さ

### 戻り値
成功すると`true`、次の場合は`false`を返す。
- 円の幅もしくは高さが0未満
- 描画が開始されていない
- DirectXインターフェースが構築できていない

### 備考
- この関数は`Graphic::StartDrawing`〜`Graphic::EndDrawing`の間で使える、マスクのヘルパー関数です。
- `Graphic::RemoveMask`が呼び出されるまでマスクが適用されます。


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


## ::ResetRenderingTarget
````
bool ResetRenderingTarget();
````
### 効果
描画先をデフォルトに戻す。

### 引数
なし

### 戻り値
成功すると`true`、次の場合は`false`を返す。
- DirectXインターフェースが構築できていない


## ::GetTextureFromRT
````
Texture GetTextureFromRT(const RenderingTarget & rt);
````
### 効果
レンダリングターゲットからテクスチャを取得する。

### 引数
**`rt`**  
テクスチャを取得するレンダリングターゲット

### 戻り値
レンダリングターゲットの内容を保持した`Texture`インスタンスを返します。
`rt`が無効な場合は、空の`Texture`インスタンスを返します。

### 備考
- レンダリングターゲットはそのままでは描画できないので、一度テクスチャを取得してそれを描画する必要があります。
- レンダリングターゲットの内容はテクスチャに反映されるので、レンダリングターゲットを更新するたびに取得する必要はありません。



## ::IsReady
````
bool IsReady();
````
### 効果
DirectXインターフェースの構築ができたかを返す。

### 引数
なし

### 戻り値
構築できていれば`true`、そうでなければ`false`を返す。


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
- `Graphic::StartDrawing`が呼ばれている


## ::GetNumOfPixels
````
Size GetNumOfPixels();
````
### 効果
DirectXが描画するバックバッファのサイズを取得する。

### 引数
なし

### 戻り値
バックバッファのサイズ。単位はピクセル。

### 備考
- バックバッファとは、ウィンドウに表示する前にDirectXが描画結果を書き込むためのバッファです。
- ウィンドウモード時は、`Graphic::Create`の引数に渡した値になります。フルスクリーン時は、ディスプレイの解像度になります。
- `Graphic::Create`を呼び出す前にこの関数を呼び出した場合、戻り値は不定です。


## ::GetMultiSampleLevel
````
size_t GetMultiSampleLevel();
````
### 効果
アンチエイリアシングの強度を取得する。

### 引数
なし

### 戻り値
現在適用されているアンチエイリアシングの強度。適用されていない場合、0を返す。
適用されている場合、2〜16の15段階でその強度を返す。

### 備考
- `Graphic::Create`を呼び出す前にこの関数を呼び出した場合、戻り値は不定です。


## ::GetMultiSampleQuality
````
size_t GetMultiSampleQuality();
````
### 効果
アンチエイリアシングの品質を取得する。

### 引数
なし

### 戻り値
アンチエイリアシングの品質

### 備考
- `Graphic::Create`を呼び出す前にこの関数を呼び出した場合、戻り値は不定です。




## ::GetDeviceType
````
DeviceType GetDeviceType();
````
### 効果
構築したDirectXのデバイスの種類を取得する。

### 引数
なし

### 戻り値
デバイスの種類。`DeviceType`列挙体で表現されます。  
`DeviceType::Hardware` ... ハードウェア。高速。  
`DeviceType::Reference` ... 精度を重視した開発用デバイス。低速。

### 備考
- 基本的に`DeviceType::Hardware`になります。


## ::GetVertexProcessType
````
VertexProcessType GetVertexProcessType();
````
### 効果
頂点処理の種類を取得する。

### 引数
なし

### 戻り値
頂点処理の種類。`VertexProcessType`列挙体で表現されます。  
`VertexProcessType:Hardware:` ...ハードウェアで頂点処理を行う  
`VertexProcessType:Software:` ...ソフトウェアで頂点処理を行う

### 備考
- 基本的に、頂点処理はハードウェアが採用されます。デバイスが対応していない場合のみ、ソフトウェアが採用されます




