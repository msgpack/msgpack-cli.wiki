# Unpacking.UnpackCharStream Method (Stream, Encoding)
 

Unpacks raw value from the specified <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> as <a href="T_MsgPack_UnpackingStreamReader">UnpackingStreamReader</a> with specified encoding.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static UnpackingStreamReader UnpackCharStream(
	Stream source,
	Encoding encoding
)
```

**VB**<br />
``` VB
Public Shared Function UnpackCharStream ( 
	source As Stream,
	encoding As Encoding
) As UnpackingStreamReader
```

**VB Usage**<br />
``` VB Usage
Dim source As Stream
Dim encoding As Encoding
Dim returnValue As UnpackingStreamReader

returnValue = Unpacking.UnpackCharStream(source, 
	encoding)
```

**C++**<br />
``` C++
public:
static UnpackingStreamReader^ UnpackCharStream(
	Stream^ source, 
	Encoding^ encoding
)
```

**F#**<br />
``` F#
static member UnpackCharStream : 
        source : Stream * 
        encoding : Encoding -> UnpackingStreamReader 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">System.IO.Stream</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> which contains Message Pack binary stream.</dd><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">System.Text.Encoding</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a> to decode binary stream.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_UnpackingStreamReader">UnpackingStreamReader</a><br />The <a href="T_MsgPack_UnpackingStreamReader">UnpackingStreamReader</a> which represents raw value stream as UTF-8 string.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*source* is `null`. Or, *encoding* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>The CanRead of *source* is `false`.</td></tr><tr><td><a href="T_MsgPack_UnpackException">UnpackException</a></td><td>*source* is not valid MessagePack stream. Note that the state of *source* will be unpredictable espicially it is not seekable.</td></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>The unpacked result in the *source* is not raw binary. Note that the state of *source* will be unpredictable espicially it is not seekable.</td></tr></table>

## Remarks

if *source* contains invalid sequence as specified encoding string, the <a href="http://msdn2.microsoft.com/en-us/library/9wtswedd" target="_self">DecoderFallbackException</a> may occurs on read char.

<a href="T_MsgPack_UnpackingStreamReader">UnpackingStreamReader</a> does not own *source*, so *source* still should be closed.

When the type of packed value is not known, use <a href="M_MsgPack_Unpacking_UnpackObject_2">UnpackObject(Stream)</a> instead.


## See Also


#### Reference
<a href="T_MsgPack_Unpacking">Unpacking Class</a><br /><a href="Overload_MsgPack_Unpacking_UnpackCharStream">UnpackCharStream Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />