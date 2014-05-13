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
| <a name="URLSafe64String"></a>URLSafe64String | A-Z,a-z,0-9,-_ から構成された、URLの一部としてそのまま利用できるBase64 です。<br />`+`の代わりに`-`を使い、`/`の代わりに`_` を使います。末尾のパディング(=)はありません |

<a name="Base64">
# Base64

Base64(source:String):Base64String は、[Base64.btoa](#Base64.btoa) の alias です。

<a name="Base64.btoa">
## Base64.btoa

Base64.btoa(source:String):Base64String は、 source を Base64 文字列に変換します。

XMLHttpRequest の responseText から取得した、high-order byte (0x7f00) を含むバイナリ文字列を Base64 に変換することもできます。

Browser と Node.js で実装が異なります。

```js
// source code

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

// for Node.js

function Buffer_btoa(source) { // @arg String: binary string.
                               // @ret Base64String:
                               // @help: Base64.btoa
                               // @desc: Base64 encode wrapper
//{@assert
    _if(!Valid.type(source, "String"), Base64.btoa, "source");
//}@assert

    return new Buffer(source, "ascii").toString("base64");
}
```

<a name="Base64.atob">
## Base64.atob

Base64.atob(base64:Base64String):String は、Base64 文字列を 文字列に戻します。

Browser と Node.js で実装が異なります。

```js
// source code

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

// for Node.js

function Buffer_atob(source) { // @arg Base64String:
                               // @ret String:
                               // @help: Base64.atob
                               // @desc: Base64 decode wrapper
//{@assert
    _if(!Valid.type(source, "String"), Base64.atob, "source");
//}@assert

    return new Buffer(source, "base64").toString("ascii");
}
```

<a name="Base64.encode">
## Base64.encode

Base64.encode(source:[ByteArray][]):[Base64String][] は、 source の 0〜255 の数値の配列を [Base64String][] に変換します。

Browser と Node.js で実装が異なります。

```js
// source code

function Base64_encode(source) { // @arg ByteArray: [0xff, ...]
                                 // @ret Base64String:
                                 // @help: Base64.encode
                                 // @desc: ByteArray to Base64String.
    return ByteArray["toString"](Base64_encodeArray(source));
}

// Node.js

function Buffer_encode(source) { // @arg ByteArray: [0xff, ...]
                                 // @ret Base64String/URLSafe64String:
                                 // @help: Base64.encode
                                 // @desc: ByteArray to Base64String.
//{@assert
    _if(!Valid.type(source, "Array"), Base64.encode, "source");
//}@assert

    return new Buffer(source).toString("base64");
}
```

<a name="Base64.decode">
## Base64.decode

Base64.decode(source:Base64String):ByteArray は、Base64 文字列を受け取り、0〜255 の数値の配列を返します。

Browser と Node.js で実装が異なります。

```js
// source code

function Base64_decode(source) { // @arg Base64String:
                                 // @ret ByteArray: [0xff, ...]
                                 // @help: Base64.decode
                                 // @desc: Base64String to ByteArray.
    return Base64_decodeArray( ByteArray["fromString"](source) );
}

// Node.js

function Buffer_decode(source) { // @arg Base64String:
                                 // @ret ByteArray: [0xff, ...]
                                 // @help: Base64.decode
                                 // @desc: Base64String to ByteArray.
//{@assert
    _if(!Valid.type(source, "String"), Base64.decode, "source");
//}@assert

    return Array.prototype.slice.call( new Buffer(source, "base64") ); // Buffer -> Array
}
```

## Base64.encodeArray

Base64.encodeArray(source:[ByteArray][]):[Base64ByteArray][] は、0〜255 の数値の配列を Base64 化した数値の配列に変換します。

```js
```

## Base64.decodeArray

Base64.decodeArray(source:[Base64ByteArray][]):[ByteArray][] は、Base64 化した数値の配列を 0〜255 の数値の配列に変換します。

```js
```

## Base64.encodeTypedArray
Base64.encodeTypedArray(source:[Uint8Array][]):[Base64Uint8Array][] は、0〜255 の数値の配列を Base64 化した数値の TypedArray に変換します。

```js
```

## Base64.decodeTypedArray
Base64.decodeTypedArray(source:[Base64Uint8Array][]):[Uint8Array][] は、Base64 化した数値の TypedArray を 0〜255 の数値の配列に変換します。

```js
```

## Base64.toURLSafe64
Base64.toURLSafe64(source:[Base64String][]):[URLSafe64String][] は、


## Base64.fromURLSafe64
Base64.fromURLSafe64(source:[URLSafe64String][]):[Base64String][] は、



[TypedArray]: https://developer.mozilla.org/ja/docs/Web/JavaScript/Typed_arrays
[ByteArray.js]: https://github.com/uupaa/ByteArray.js

[ByteArray]: #ByteArray
[Base64ByteArray]: #Base64ByteArray
[Base64Uint8Array]: #Base64Uint8Array
[Uint8Array]: #Uint8Array
[Base64String]: #Base64String
[URLSafe64String]: #URLSafe64String
