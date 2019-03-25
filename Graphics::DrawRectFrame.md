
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

