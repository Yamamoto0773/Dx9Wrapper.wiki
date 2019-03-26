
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
