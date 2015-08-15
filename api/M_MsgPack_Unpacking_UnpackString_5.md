# Unpacking.UnpackString Method (Stream, Encoding)
 

Unpacks <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a> value from the specified <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> with specified encoding.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static string UnpackString(
	Stream source,
	Encoding encoding
)
```

**VB**<br />
``` VB
Public Shared Function UnpackString ( 
	source As Stream,
	encoding As Encoding
) As String
```

**VB Usage**<br />
``` VB Usage
Dim source As Stream
Dim encoding As Encoding
Dim returnValue As String

returnValue = Unpacking.UnpackString(source, 
	encoding)
```

**C++**<br />
``` C++
public:
static String^ UnpackString(
	Stream^ source, 
	Encoding^ encoding
)
```

**F#**<br />
``` F#
static member UnpackString : 
        source : Stream * 
        encoding : Encoding -> string 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">System.IO.Stream</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> which contains Message Pack binary stream.</dd><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">System.Text.Encoding</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a> to decode binary stream.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a><br />The unpacked <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a> value.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*source* is `null`. Or *encoding* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>The CanRead of *source* is `false`.</td></tr><tr><td><a href="T_MsgPack_UnpackException">UnpackException</a></td><td>*source* is not valid MessagePack stream. Note that the state of *source* will be unpredictable espicially it is not seekable.</td></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>The unpacked result in the *source* is not raw binary. Or, the unpacked result in the *source* is invalid as specified encoding byte stream. Note that the state of *source* will be unpredictable espicially it is not seekable.</td></tr></table>

## Remarks

The processed bytes count can be calculated via Position of *source* when the CanSeek is `true`.

When the type of packed value is not known, use <a href="M_MsgPack_Unpacking_UnpackObject_2">UnpackObject(Stream)</a> instead.


## See Also


#### Reference
<a href="T_MsgPack_Unpacking">Unpacking Class</a><br /><a href="Overload_MsgPack_Unpacking_UnpackString">UnpackString Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />