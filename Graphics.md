## 概要

`Graphics`クラスは、DirectXインターフェースの管理とさまざまな描画用関数を提供します。
`Singleton`クラスを継承しているため、メンバ関数にアクセスする前に`GetInstance`を使ってインスタンスを取得して下さい。

## メンバ関数
### 構築

|名前|概要|
|---|---|
|[Create](../wiki/Graphics::Create)|DirectXインターフェースを構築する|

### 画面の更新
|名前|概要|
|---|---|
|[StartDrawing](../wiki/Graphics::StartDrawing)|描画開始を宣言する|
|[EndDrawing](../wiki/Graphics::EndDrawing)|描画終了を宣言し、画面を更新する|
|[ClearRenderingTarget](../wiki/Graphics::ClearRenderingTarget)|画面をクリアする|


### 描画の設定
|名前|概要|
|---|---|
|[SetClearColor](../wiki/Graphics::SetClearColor)|画面をクリアするときの色を設定する|
|[SetBlendMode](../wiki/Graphics::SetBlendMode)|ブレンドモードを設定する|
|[SetTextureSamplerState](../wiki/Graphics::SetTextureSamplerState)|テクスチャを描画するときの補間方法を設定する|



### 図形の描画
|名前|概要|
|---|---|
|[DrawLine](../wiki/Graphics::DrawLine)|線を描画する|
|[DrawRect](../wiki/Graphics::DrawRect)|塗りつぶし矩形を描画する|
|[DrawRectFrame](../wiki/Graphics::DrawRectFrame)|矩形の枠線を描画する|
|[DrawCircle](../wiki/Graphics::DrawCircle)|円を描画する|
|[DrawCircleFrame](../wiki/Graphics::DrawCircleFrame)|円の枠線を描画する|



### マスク
|名前|概要|
|---|---|
|[StartMaskWriting](../wiki/Graphics::StartMaskWriting)|マスクへの書き込み開始を宣言する|
|[EndMaskWriting](../wiki/Graphics::EndMaskWriting)|マスクへの書き込み終了を宣言する|
|[SetMask](../wiki/Graphics::SetMask)|マスクを現在の描画に適用する|
|[RemoveMask](../wiki/Graphics::RemoveMask)|マスクを解除する|
|[ClearMask](../wiki/Graphics::ClearMask)|マスクの内容をクリアする|
|[SetMaskType](../wiki/Graphics::SetMaskType)|マスクの種類を変更する|
|[GetMaskType](../wiki/Graphics::GetMaskType)|現在のマスクの種類を取得する|
|[SetRectMask](../wiki/Graphics::SetRectMask)|矩形領域のマスクを作成し、現在の描画に適用する|
|[SetCircleMask](../wiki/Graphics::SetCircleMask)|円形領域のマスクを作成し、現在の描画に適用する|


### レンダリングターゲット
|名前|概要|
|---|---|
|[CreateRenderingTarget](../wiki/Graphics::CreateRenderingTarget)|レンダリングターゲットを作成する|
|[SetRenderingTarget](../wiki/Graphics::SetRenderingTarget)|描画対象を変更する|
|[GetTextureFromRT](../wiki/Graphics::GetTextureFromRT)|レンダリングターゲットからテクスチャを取得する|
|[ResetRenderingTarget](../wiki/Graphics::ResetRenderingTarget)|描画対象をデフォルトに戻す|


### 状態取得
|名前|概要|
|---|---|
|[IsReady](../wiki/Graphics::IsReady)|DirecXのインターフェースが構築できたか返す|
|[IsDrawable](../wiki/Graphics::IsDrawable)|現在描画できるか返す|
|[GetNumOfPixels](../wiki/Graphics::GetNumOfPixels)|描画できるピクセル数を取得する|
|[GetMultiSampleLevel](../wiki/Graphics::GetMultiSampleLevel)|アンチエイリアシングの強度を取得する|
|[GetMultiSampleQuality](../wiki/Graphics::GetMultiSampleQuality)|アンチエイリアシングの品質を取得する|
|[GetDeviceType](../wiki/Graphics::GetDeviceType)|構築したDirectXのデバイスの種類を取得する|
|[GetVertexProcessType](../wiki/Graphics::GetVertexProcessType)|頂点処理の種類を取得する|


