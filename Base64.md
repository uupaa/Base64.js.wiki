# Base64.js
Base64.js は、String/Array/Uint8Array と Base64String/Base64ByteArray/Base64Uint8Array の相互変換機能を提供します。

| API |               |
|-----|---------------|
| [Base64.btoa][] | String を [Base64String][] に変換します |
| [Base64.atob][] | [Base64String][] を String に変換します |
| [Base64.encode][] | 0〜255までの数値の配列 [ByteArray][] を [Base64String][] に変換します | 
| [Base64.decode][] | [Base64String][] を 0〜255までの数値の配列 [ByteArray][] に変換します |
| [Base64.encodeArray][] | [ByteArray][] を [Base64ByteArray][] に変換します |
| [Base64.encodeTypedArray][] | [Uint8Array][] を [Base64Uint8Array][] に変換します |
| [Base64.decodeTypedArray][] | [Base64Uint8Array][] を [Uint8Array][] に変換します |
| [Base64.toURLSafe64][]   | [Base64String][] を [URLSafe64String][] に変換します | 
| [Base64.fromURLSafe64][] | [URLSafe64String][] を [Base64String][] に変換します |

| Types     | Values         |
|-----------|----------------|
| <a name="ByteArray"></a>ByteArray | 0〜255 までの数値(ASCII 文字コード)で構成された配列です |
| <a name="Base64ByteArray"></a>Base64ByteArray | 0〜255 までの数値(Base64 化された ASCII 文字コード)で構成された配列です |
| <a name="Base64Uint8Array"></a>Base64Uint8Array | 0〜255 までの数値(Base64 化された ASCII 文字コード)で構成された Uint8Array です |
| <a name="Uint8Array"></a>Uint8Array | UINT8(0〜255)の数値で構成された [TypedArray][] です |
| <a name="Base64String"></a>Base64String | A-Z,a-z,0-9,+,/ と末尾のパディング(= または ==)から構成される文字列です |
| <a name="URLSafe64String"></a>URLSafe64String | A-Z,a-z,0-9,-_ から構成された、URLの一部としてそのまま利用できるBase64 の亜種です。<br />`+`の代わりに`-`を使い、`/`の代わりに`_` を使います。末尾のパディング(=, ==)はありません |

<a name="Base64">
# Base64

Base64(source:String):[Base64String][] は、[Base64.btoa](#Base64.btoa) の alias です。

<a name="Base64.btoa">
## Base64.btoa

Base64.btoa(source:String):[Base64String][] は、String を [Base64String][] に変換します。

XMLHttpRequest の responseText から取得した、high-order byte (0x7f00) を含むバイナリ文字列を [Base64String][] に変換できます。

```js
function Base64_btoa(source) { // @arg String: binary string.
                               // @ret Base64String:
                               // @help: Base64.btoa
                               // @desc: Base64 encode wrapper
//{@assert
    _if(!Valid.type(source, "String"), Base64.btoa, "source");
//}@assert

    if ("btoa" in global) {
        try {
            return global["btoa"](source); // String to Base64String
        } catch (o_o) {
            // maybe. binary data has high-order bytes(non ascii value)
        }
        return global["btoa"]( ByteArray["toString"]( ByteArray["fromString"](source) ) ); // low-pass filter
    }
    return Base64_encode( ByteArray["fromString"](source) );
}
```

<a name="Base64.atob">
## Base64.atob

Base64.atob(base64:[Base64String][]):String は、[Base64String][] を String に変換します。

```js
function Base64_atob(source) { // @arg Base64String:
                               // @ret String:
                               // @help: Base64.atob
                               // @desc: Base64 decode wrapper
//{@assert
    _if(!Valid.type(source, "String"), Base64.atob, "source");
//}@assert

    if ("atob" in global) {
        try {
            return global["atob"](source);
        } catch (o_o) {
            // maybe. broken base64 data
        }
    }
    return ByteArray["toString"]( Base64_decode(source) );
}
```

```js
var source = "1234567890ABCDEFGHIJKLMN";
var base64 = Base64.btoa(source); // "MTIzNDU2Nzg5MEFCQ0RFRkdISUpLTE1O"
var revert = Base64.atob(base64);

console.log(source === revert); // -> true
```

<a name="Base64.encode">
## Base64.encode

Base64.encode(source:[ByteArray][]):[Base64String][] は、 source の 0〜255 の数値の配列を [Base64String][] に変換します。

```js
function Base64_encode(source) { // @arg ByteArray: [0xff, ...]
                                 // @ret Base64String:
                                 // @help: Base64.encode
                                 // @desc: ByteArray to Base64String.
    return ByteArray["toString"](Base64_encodeArray(source));
}
```

```js
var source = "1234567890ABCDEFGHIJKLMN"; // -> "MTIzNDU2Nzg5MEFCQ0RFRkdISUpLTE1O"
var base64 = Base64.encode( ByteArray.fromString(source) );
var revert = ByteArray.toString( Base64.decode(base64) );

console.log(revert === source); // -> true
```


<a name="Base64.decode">
## Base64.decode

Base64.decode(source:[Base64String][]):[ByteArray][] は、[Base64String][] を受け取り、0〜255 の数値の配列を返します。

```js
function Base64_decode(source) { // @arg Base64String:
                                 // @ret ByteArray: [0xff, ...]
                                 // @help: Base64.decode
                                 // @desc: Base64String to ByteArray.
    return Base64_decodeArray( ByteArray["fromString"](source) );
}
```

## Base64.encodeArray

Base64.encodeArray(source:[ByteArray][]):[Base64ByteArray][] は、0〜255 の数値の配列を Base64 化した数値の配列に変換します。

```js
function Base64_encodeArray(source) { // @arg ByteArray: [0xff, ...]
                                      // @ret Base64ByteArray:
                                      // @help: Base64.encodeArray
                                      // @desc: ByteArray to Base64ByteArray.
//{@assert
    _if(!Valid.type(source, "Array"), Base64.encodeArray, "source");
//}@assert

    var result = [];
    var c = 0, i = -1, iz = source.length;
    var pad = [0, 2, 1][iz % 3];
    var code = BASE64_ENCODE;

    --iz;
    while (i < iz) {
        c = ((source[++i] & 0xff) << 16) |
            ((source[++i] & 0xff) <<  8) |
             (source[++i] & 0xff); // 24bit

        result.push( code[(c >> 18) & 0x3f],
                     code[(c >> 12) & 0x3f],
                     code[(c >>  6) & 0x3f],
                     code[ c        & 0x3f] );
    }
    if (pad > 1) {
        result[result.length - 2] = 61; // "=";
    }
    if (pad > 0) {
        result[result.length - 1] = 61; // "=";
    }
    return result;
}
```

```js
var source = [0, 1, 2, 3];
var base64 = Base64.encodeArray( source );
var revert = Base64.decodeArray( base64 );

console.log( JSON.stringify(Array.prototype.slice.call(source)) ===
             JSON.stringify(Array.prototype.slice.call(revert)) ); // -> true
```

## Base64.decodeArray

Base64.decodeArray(source:[Base64ByteArray][]):[ByteArray][] は、Base64 化した数値の配列を 0〜255 の数値の配列に変換します。

```js
function Base64_decodeArray(source) { // @arg Base64ByteArray:
                                      // @ret ByteArray: result [0xff, ...]
                                      // @help: Base64.decodeArray
                                      // @desc: Base64ByteArray to ByteArray.
//{@assert
    _if(!Valid.type(source, "Array"), Base64.byteDecode, "source");
//}@assert

    var result = [];
    var c = 0, i = 0, iz = source.length - 1;
    var code = BASE64_DECODE;

    while (i < iz) {                       // 00000000|00000000|00000000 (8 x 3 = 24bit)
        c = (code[source[i++]] << 18)      // 111111  |        |         (Base64 6bit)
          | (code[source[i++]] << 12)      //       22|2222    |         (Base64 6bit)
          | (code[source[i++]] <<  6)      //         |    3333|33       (Base64 6bit)
          |  code[source[i++]];            //         |        |  444444 (Base64 6bit)
                                           //    v        v        v
        result.push( (c >> 16) & 0xff,     // 11111122                   (8bit)
                     (c >>  8) & 0xff,     //          22223333          (8bit)
                      c        & 0xff );   //                   33444444 (8bit)
    }
    if (source[source.length - 2] === 61) {
        result.length -= 2;
    } else if (source[source.length - 1] === 61) {
        result.length -= 1;
    }
    return result;
}
```

## Base64.encodeTypedArray
Base64.encodeTypedArray(source:[Uint8Array][]):[Base64Uint8Array][] は、0〜255 の数値の配列を Base64 化した数値の TypedArray に変換します。

```js
function Base64_encodeTypedArray(source) { // @arg Uint8Array: [0xff, ...]
                                           // @ret Uint8Array:
                                           // @help: Base64.encodeTypedArray
                                           // @desc: Uint8Array to Base64Uint8Array.
//{@assert
    _if(!Valid.type(source, "Uint8Array"), Base64.encodeTypedArray, "source");
//}@assert

    var resultLength = Math.ceil(source.length / 3) * 4;
    var resultIndex = 0;
    var result = new Uint8Array(resultLength);

    var c = 0, i = -1, iz = source.length;
    var pad = [0, 2, 1][iz % 3]; // 0 or 1 or 2
    var code = BASE64_ENCODE;

    --iz;
    while (i < iz) {
        c =  ((source[++i] & 0xff) << 16) |
             ((source[++i] & 0xff) <<  8) |
              (source[++i] & 0xff); // 24bit

        result[resultIndex++] = code[(c >> 18) & 0x3f];
        result[resultIndex++] = code[(c >> 12) & 0x3f];
        result[resultIndex++] = code[(c >>  6) & 0x3f];
        result[resultIndex++] = code[ c        & 0x3f];
    }

    if (pad > 1) {
        result[resultIndex - 2] = 61; // "="
    }
    if (pad > 0) {
        result[resultIndex - 1] = 61; // "="
    }
    return result;
}
```

```js
var source = [0, 1, 2, 3];
var typedSource = new Uint8Array(source);
var typedBase64 = Base64.encodeTypedArray( typedSource );
var typedRevert = Base64.decodeTypedArray( typedBase64 );

console.log( JSON.stringify(Array.prototype.slice.call(typedSource)) ===
             JSON.stringify(Array.prototype.slice.call(typedRevert)) );
```

## Base64.decodeTypedArray
Base64.decodeTypedArray(source:[Base64Uint8Array][]):[Uint8Array][] は、Base64 化した数値の TypedArray を 0〜255 の数値の配列に変換します。

```js
function Base64_decodeTypedArray(source) { // @arg Uint8Array:
                                           // @ret Uint8Array: result [0xff, ...]
                                           // @help: Base64.decodeTypedArray
                                           // @desc: Base64Uint8Array to Uint8Array.
//{@assert
    _if(!Valid.type(source, "Uint8Array"), Base64.decodeTypedArray, "source");
//}@assert

    var result = new Uint8Array(source.length);
    var resultIndex = 0;
    var c = 0, i = 0, iz = source.length - 1;
    var code = BASE64_DECODE;

    while (i < iz) {                              // 00000000|00000000|00000000 (8 x 3 = 24bit)
        c = (code[source[i++]] << 18)             // 111111  |        |         (Base64 6bit)
          | (code[source[i++]] << 12)             //       22|2222    |         (Base64 6bit)
          | (code[source[i++]] <<  6)             //         |    3333|33       (Base64 6bit)
          |  code[source[i++]];                   //         |        |  444444 (Base64 6bit)
                                                  //    v        v        v
        result[resultIndex++] = (c >> 16) & 0xff; // 11111122                   (8bit)
        result[resultIndex++] = (c >>  8) & 0xff; //          22223333          (8bit)
        result[resultIndex++] =  c        & 0xff; //                   33444444 (8bit)
    }
    if (source[source.length - 2] === 61) {
        return result.subarray(0, resultIndex - 2);
    } else if (source[source.length - 1] === 61) {
        return result.subarray(0, resultIndex - 1);
    }
    return result.subarray(0, resultIndex);
}
```

## Base64.toURLSafe64
Base64.toURLSafe64(source:[Base64String][]):[URLSafe64String][] は、[Base64String][] を [URLSafe64String][] に変換します。

```js
function Base64_toURLSafe64(source) { // @arg Base64String:
                                      // @ret URLSafe64String:
                                      // @help: Base64.toURLSafe64
                                      // @desc: Base64String to URLSafe64String.
//{@assert
    _if(!Valid.type(source, "String"), Base64_toURLSafe64, "source");
//}@assert

    return source.replace(/\=+$/g, ""). // remove tail "=="
                  replace(/\+/g, "-").  // replace "+" -> "-",
                  replace(/\//g, "_");  // replace "/" -> "_"
}
```

```js
function testURLSafe64(next) {

    var source = "0=~|"; // -> URLSafe64("0=~|") -> "MD1-fA"
                         // ->    Base64("0=~|") -> "MD1+fA=="
    var urlsafe64 = Base64.toURLSafe64( Base64.encode( ByteArray.fromString(source) ) );
    var revert = ByteArray.toString( Base64.decode( Base64.fromURLSafe64( urlsafe64 ) ) );

    if (source !== revert || /[\+\/\=]/.test(urlsafe64)) {
        next && next.miss();
    } else {
        next && next.pass();
    }
}
```


## Base64.fromURLSafe64
Base64.fromURLSafe64(source:[URLSafe64String][]):[Base64String][] は、[URLSafe64String][] を [Base64String][] に変換します。

```js
function Base64_fromURLSafe64(source) { // @arg URLSafe64String:
                                        // @ret Base64String:
                                        // @help: Base64.fromURLSafe64
                                        // @desc: URLSafe64String to Base64String.
//{@assert
    _if(!Valid.type(source, "String"), Base64_fromURLSafe64, "source");
//}@assert

    var result = source.replace(/\-/g, "+").replace(/_/g, "/");

    switch (result.length % 4) {
    case 1: result += "="; break;
    case 2: result += "==";
    }
    return result;
}
```


[TypedArray]: https://developer.mozilla.org/ja/docs/Web/JavaScript/Typed_arrays
[ByteArray.js]: https://github.com/uupaa/ByteArray.js

[ByteArray]: #ByteArray
[Base64ByteArray]: #Base64ByteArray
[Base64Uint8Array]: #Base64Uint8Array
[Uint8Array]: #Uint8Array
[Base64String]: #Base64String
[URLSafe64String]: #URLSafe64String

[Base64.btoa]: #Base64.btoa
[Base64.atob]: #Base64.atob
[Base64.encode]: #Base64.encode
[Base64.decode]: #Base64.decode
[Base64.encodeArray]: #Base64.encodeArray
[Base64.decodeArray]: #Base64.decodeArray
[Base64.encodeTypedArray]: #Base64.encodeTypedArray
[Base64.decodeTypedArray]: #Base64.decodeTypedArray
[Base64.toURLSafe64]: #Base64.toURLSafe64
[Base64.fromURLSafe64]: #Base64.fromURLSafe64


