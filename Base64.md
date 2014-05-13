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
| <a name="ByteArray"></a>ByteArray | 0〜255 までの数値(ASCII 文字コード)で構成された配列 |
| <a name="Base64ByteArray"></a>Base64ByteArray | 0〜255 までの数値(Base64 化された ASCII 文字コード)で構成された配列 |
| <a name="Base64Uint8Array"></a>Base64Uint8Array | 0〜255 までの数値(Base64 化された ASCII 文字コード)で構成された Uint8Array |
| <a name="Uint8Array"></a>Uint8Array | UINT8(0〜255)の数値で構成された [TypedArray][] |
| <a name="Base64String"></a>Base64String | A-Z,a-z,0-9,+,/ と末尾のパディング(= または ==)から構成される文字列 |
| <a name="URLSafeString"></a>URLSafeString | A-Z,a-z,0-9,-_ から構成される文字列です。Base64String と異なり末尾のパディングはなし |





Base64 文字列 または URLSafe64 文字列への変換と復元機能を提供します。

URLBase64 文字列は、URL にそのまま埋め込めない文字(`+` `/` `=`)を、安全な文字(`-` `_`)に変換し、末尾の`=`を削除したものです。

Base64.js は BinaryString.js の機能を利用しています。

<a name="Base64">
# Base64

Base64(source:String, hasHighOrderByte:Boolean = false):Base64String は、[Base64.btoa](#Base64.btoa) の alias です。

<a name="Base64.btoa">
## Base64.btoa

Base64.btoa(source:String, hasHighOrderByte:Boolean = false):Base64String は、 source を Base64 文字列に変換します。

XHR 由来の high-order byte (0x7f00) を含むバイナリ文字列を Base64 に変換する場合は、hasHighOrderByte に true を指定します。

```js
function Base64_btoa(source,             // @arg String:
                     hasHighOrderByte) { // @arg Boolean(= false): true is has high-order byte (0x7f).
                                         // @ret Base64String:
                                         // @help: Base64.btoa
    :
}
```

<a name="Base64.atob">
## Base64.atob

Base64.atob(base64:Base64String):String は、Base64 文字列を 文字列に戻します。

```js
function Base64_atob(base64) { // @arg Base64String:
                               // @ret String:
                               // @help: Base64.atob
    :
}
```

<a name="Base64.encode">
## Base64.encode

Base64.encode(source:UTF16CharCodeArray, toURLSafe64:Boolean = false):Base64String/URLSafe64String は、 source に 数値化されたUTF16の文字コードの配列を受け取り、Base64 文字列に変換します。

toURLSafe64 に true を指定すると、URLSafe64 文字列に変換します。

```js
function Base64_encode(source,        // @arg UTF16CharCodeArray:
                       toURLSafe64) { // @arg Boolean(= false): true is URLSafe64
                                      // @ret Base64String/URLSafe64String:
                                      // @help: Base64.encode
                                      // @desc: UTF16CharCodeArray to Base64String
    :
}
```

<a name="Base64.decode">
## Base64.decode

Base64.decode(source:Base64String/URLSafe64String):UTF16CharCodeArray は、Base64 文字列 または URLSafe64 文字列を受け取り、数値化されたUTF16の文字コードの配列を返します。

```js
function Base64_decode(source) { // @arg Base64String/URLSafe64String:
                                 // @ret UTF16CharCodeArray:
                                 // @help: Base64.decode
                                 // @desc: Base64String to UTF16CharCodeArray
    :
}
```

[TypedArray]: https://developer.mozilla.org/ja/docs/Web/JavaScript/Typed_arrays
[ByteArray.js]: https://github.com/uupaa/ByteArray.js

[ByteArray]: #ByteArray
[Base64ByteArray]: #Base64ByteArray
[Base64Uint8Array]: #Base64Uint8Array
[Uint8Array]: #Uint8Array
[Base64String]: #Base64String
[URLSafeString]: #URLSafeString