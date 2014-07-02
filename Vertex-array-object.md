頂点バッファの一連の設定を記憶し、レンダリング時の記述を簡潔にするための拡張機能。

- [bindBuffer](バッファオブジェクト#bindbuffer)
- [enableVertexAttribArray](ユニフォームと頂点属性#enablevertexattribarray)
- [vertexAttribPointer](ユニフォームと頂点属性#vertexattribpointer)

VAOをバインドした後、上記のメソッドを呼び出す。レンダリング時には設定を記憶したVAOをバインドする。

```javascript
var ext = gl.getExtension("OES_vertex_array_object");
```
### bindVertexArrayOES
VAOをバインドする。
```
void bindVertexArrayOES(Object arrayObject)
```
- `arrayObject`: バインドするVAOを指定する。nullを指定した場合、デフォルトのVAOがバインドされる。

### createVertexArrayOES
VAOを作成する。
```
Object createVertexArrayOES()
```
- `return`: 作成されたVAOを返す。

### deleteVertexArrayOES
VAOを削除する。
```
void deleteVertexArrayOES(Object arrayObject)
```
- `arrayObject`: 削除するVAOを指定する。

### isVertexArrayOES
VAOか判定する。
```
bool isVertexArrayOES(Object arrayObject)
```