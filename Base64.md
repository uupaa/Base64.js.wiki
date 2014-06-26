Base64.js は、文字列や数値化された文字列の配列を Base64 でエンコードまたはデコードします。

| API |               |
|-----|---------------|
| [Base64.btoa](#base64btoa)     | String を [Base64String][] に変換します |
| [Base64.atob](#base64atob)     | [Base64String][] を String に変換します |
| [Base64.encode](#base64encode) | [Uint8Array][] を [Base64Uint8Array][] に変換します |
| [Base64.decode](#base64decode) | [Base64Uint8Array][] を [Uint8Array][] に変換します |

| Types     | Values         |
|-----------|----------------|
| <a name="Base64Uint8Array"></a>Base64Uint8Array | 0〜255 までの数値(Base64 化された ASCII 文字コード)で構成された Uint8Array です |
| <a name="Uint8Array"></a>Uint8Array | UINT8(0〜255)の数値で構成された [TypedArray][] です |
| <a name="Base64String"></a>Base64String | A-Z,a-z,0-9,+,/ と末尾のパディング(= または ==)から構成される文字列です |

## Base64

Base64(source:String):[Base64String][] は、[Base64.btoa](#Base64.btoa) の alias です。

## Base64.btoa

Base64.btoa(source:String):[Base64String][] は、String を [Base64String][] に変換します。

XMLHttpRequest の responseText から取得した、high-order byte (0x7f00) を含むバイナリ文字列を [Base64String][] に変換できます。

```js
function Base64_btoa(source) { // @arg BinaryString
                               // @ret Base64String
//{@dev
    $valid($type(source, "BinaryString"), Base64_btoa, "source");
//}@dev

    if (_runOnNode) {
        return new Buffer(source, "ascii").toString("base64");
    }
    if ("btoa" in global) {
        try {
            return global["btoa"](source); // String to Base64String
        } catch (o_o) {
            // maybe. binary data has high-order bytes(non ascii value)
        }
        return global["btoa"]( _toString( _fromString(source) ) ); // low-pass filter
    }
    return _toString( Base64_encode( _fromString(source) ) );
}
```

## Base64.atob

Base64.atob(base64:[Base64String][]):String は、[Base64String][] を String に変換します。

```js
function Base64_atob(source) { // @arg Base64String
                               // @ret BinaryString
//{@dev
    $valid($type(source, "String"), Base64_atob, "source");
//}@dev

    if (_runOnNode) {
        return new Buffer(source, "base64").toString("ascii");
    }
    if ("atob" in global) {
        try {
            return global["atob"](source);
        } catch (o_o) {
            // maybe. broken base64 data
        }
    }
    return _toString( Base64_decode( _fromString(source) ) );
}
```

```js
var source = "1234567890ABCDEFGHIJKLMN";
var base64 = Base64.btoa(source); // "MTIzNDU2Nzg5MEFCQ0RFRkdISUpLTE1O"
var revert = Base64.atob(base64);

console.log(source === revert); // -> true
```


## Base64.encode
Base64.encode(source:[Uint8Array][]):[Base64Uint8Array][] は、0〜255 の数値の配列を Base64 化した数値の TypedArray に変換します。

```js
function Base64_encode(source) { // @arg Uint8Array
                                 // @ret Base64Uint8Array
                                 // @desc Uint8Array to Base64Uint8Array.
//{@dev
    $valid($type(source, "Uint8Array"), Base64_encode, "source");
//}@dev

    if (_runOnNode) {
        return new Uint8Array( _fromString( new Buffer(source).toString("base64") ) );
    }
    return _rawEncode(source);
}

function _rawEncode(source) {
    var resultLength = Math.ceil( source.length / 3 ) * 4;
    var result = new Uint8Array( resultLength );
    var c = 0, i = 0, iz = source.length;
    var resultIndex = 0;
    var pad = [0, 2, 1][iz % 3];
    var code = BASE64_ENCODE;

    for (; i < iz; resultIndex += 4, i += 3) {
        c = ((source[i    ] & 0xff) << 16) |
            ((source[i + 1] & 0xff) <<  8) |
             (source[i + 2] & 0xff); // 24bit

        result[resultIndex    ] = code[(c >> 18) & 0x3f];
        result[resultIndex + 1] = code[(c >> 12) & 0x3f];
        result[resultIndex + 2] = code[(c >>  6) & 0x3f];
        result[resultIndex + 3] = code[ c        & 0x3f];
    }
    if (pad > 1) {
        result[resultIndex - 2] = PADDING;
    }
    if (pad > 0) {
        result[resultIndex - 1] = PADDING;
    }
    return result;
}
```

```js
var source = [0, 1, 2, 3];
var typedSource = new Uint8Array(source);
var typedBase64 = Base64.encode( typedSource );
var typedRevert = Base64.decode( typedBase64 );

console.log( JSON.stringify(Array.prototype.slice.call(typedSource)) ===
             JSON.stringify(Array.prototype.slice.call(typedRevert)) ); // -> true
```



## Base64.decode
Base64.decode(source:[Base64Uint8Array][]):[Uint8Array][] は、Base64 化した数値の TypedArray を 0〜255 の数値の配列に変換します。

```js
function Base64_decode(source) { // @arg Base64Uint8Array
                                 // @ret Uint8Array
                                 // @desc Base64Uint8Array to Uint8Array.
//{@dev
    $valid($type(source, "Base64Uint8Array"), Base64_decode, "source");
//}@dev

    if (_runOnNode) {
        return new Uint8Array( new Buffer(_toString(source), "base64") );
    }
    return _rawDecode( source );
}

function _rawDecode(source) {
    var resultLength = Math.ceil( source.length / 4 ) * 3;
    var result = new Uint8Array( resultLength );
    var c = 0, i = 0, iz = source.length;
    var resultIndex = 0;
    var code = BASE64_DECODE;

    for (; i < iz; resultIndex += 3, i += 4) {      // 00000000|00000000|00000000 (8 x 3 = 24bit)
        c = (code[source[i    ]] << 18) |           // 111111  |        |         (Base64 6bit)
            (code[source[i + 1]] << 12) |           //       22|2222    |         (Base64 6bit)
            (code[source[i + 2]] <<  6) |           //         |    3333|33       (Base64 6bit)
             code[source[i + 3]];                   //         |        |  444444 (Base64 6bit)
                                                    //    v        v        v
        result[resultIndex    ] = (c >> 16) & 0xff; // 11111122                   (8bit)
        result[resultIndex + 1] = (c >>  8) & 0xff; //          22223333          (8bit)
        result[resultIndex + 2] =  c        & 0xff; //                   33444444 (8bit)
    }
    if (source[iz - 2] === PADDING) {
        return result.subarray(0, resultIndex - 2);
    } else if (source[iz - 1] === PADDING) {
        return result.subarray(0, resultIndex - 1);
    }
    return result;
}
```


[TypedArray]: https://developer.mozilla.org/ja/docs/Web/JavaScript/Typed_arrays

[Base64Uint8Array]: #Base64Uint8Array
[Uint8Array]: #Uint8Array
[Base64String]: #Base64String


