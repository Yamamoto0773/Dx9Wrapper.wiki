

## ::postDestruction
```
void postDestruction();
```
### 効果
ウィンドウの破棄をOSに通知する

### 引数
なし

### 戻り値
なし

### 備考
- 実際に破棄されるタイミングは、次に`Window::update`を実行したときです

