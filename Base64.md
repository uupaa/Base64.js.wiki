# Base64
Base64.js は Base64 文字列への変換と復元機能を提供します。  
また、URLで利用できない文字(+/=)を利用せず URL で安全に利用できるURLSafe64への変換と復元機能を提供します。

Base64.js は BinaryString.js の機能を利用しています。

<a name="Base64.btoa">
## Base64.btoa

Base64.btoa(source:String, normalize:Boolean = false):Base64String は、 source を Base64 文字列に変換します。

XHR 由来のバイナリ文字列を Base64 に変換する場合は、normalize に true を指定します。

```js
function Base64_btoa(source,      // @arg String:
                     normalize) { // @arg Boolean(= false): true is normalize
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

Base64.encode(source:UTF16CharCodeArray, toURLSafe64:Boolean = false):Base64String/URLSafe64String は、 source に UTF16 文字コードの配列を受け取り、Base64 文字列に変換します。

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

Base64.decode(source:Base64String/URLSafe64String):UTF16CharCodeArray は、Base64 文字列 または URLSafe64 文字列を受け取り、UTF16 文字コードの配列を返します。

```js
function Base64_decode(source) { // @arg Base64String/URLSafe64String:
                                 // @ret UTF16CharCodeArray:
                                 // @help: Base64.decode
                                 // @desc: Base64String to UTF16CharCodeArray
    :
}
```
