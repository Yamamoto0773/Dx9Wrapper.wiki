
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

