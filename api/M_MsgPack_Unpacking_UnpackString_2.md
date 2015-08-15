# Unpacking.UnpackString Method (Byte[], Int32, Encoding)
 

Unpacks <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a> value from specified offsetted byte array with specified encoding.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static UnpackingResult<string> UnpackString(
	byte[] source,
	int offset,
	Encoding encoding
)
```

**VB**<br />
``` VB
Public Shared Function UnpackString ( 
	source As Byte(),
	offset As Integer,
	encoding As Encoding
) As UnpackingResult(Of String)
```

**VB Usage**<br />
``` VB Usage
Dim source As Byte()
Dim offset As Integer
Dim encoding As Encoding
Dim returnValue As UnpackingResult(Of String)

returnValue = Unpacking.UnpackString(source, 
	offset, encoding)
```

**C++**<br />
``` C++
public:
static UnpackingResult<String^> UnpackString(
	array<unsigned char>^ source, 
	int offset, 
	Encoding^ encoding
)
```

**F#**<br />
``` F#
static member UnpackString : 
        source : byte[] * 
        offset : int * 
        encoding : Encoding -> UnpackingResult<string> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a>[]<br />The byte array which contains Message Pack binary stream.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />The offset to be unpacking start with.</dd><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">System.Text.Encoding</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a> to decode binary stream.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_UnpackingResult_1">UnpackingResult</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a>)<br />The <a href="T_MsgPack_UnpackingResult_1">UnpackingResult(T)</a> of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a> which contains unpacked <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a> value and processed bytes count.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*source* is `null`. Or, *encoding* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>*source* is empty. Or, the length of *source* is not greater than *offset*.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_self">ArgumentOutOfRangeException</a></td><td>*offset* is negative value.</td></tr><tr><td><a href="T_MsgPack_UnpackException">UnpackException</a></td><td>*source* is not valid MessagePack stream.</td></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>The unpacked result in the *source* is not compatible to <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a>. Or, the unpacked result in the *source* is invalid as specified encoding byte stream.</td></tr></table>

## Remarks

Invocation of this method is equivalant to call <a href="M_MsgPack_Unpacking_UnpackString_1">UnpackString(Byte[], Int32)</a> with `offset` is `0`.

When the type of packed value is not known, use <a href="M_MsgPack_Unpacking_UnpackObject">UnpackObject(Byte[])</a> instead.


## See Also


#### Reference
<a href="T_MsgPack_Unpacking">Unpacking Class</a><br /><a href="Overload_MsgPack_Unpacking_UnpackString">UnpackString Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />