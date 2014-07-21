バッファオブジェクトに型付の配列。以下のサイトを参照。

https://developer.mozilla.org/ja/docs/JavaScript/Typed_arrays/ArrayBuffer
https://developer.mozilla.org/ja/docs/Web/JavaScript/Typed_arrays/ArrayBufferView

```javascript
// 32ビット浮動小数点型の要素数20の配列をつくる
var a = new Float32Array(20);

// 配列で初期化する
var b = new Uint16Array([1, 2, 3, 4, 5]);
```