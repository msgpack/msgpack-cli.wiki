# Unpacking.UnpackSByte Method (Byte[])
 

Unpacks <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">SByte</a> value from the head of specified byte array.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[CLSCompliantAttribute(false)]
public static UnpackingResult<sbyte> UnpackSByte(
	byte[] source
)
```

**VB**<br />
``` VB
<CLSCompliantAttribute(false)>
Public Shared Function UnpackSByte ( 
	source As Byte()
) As UnpackingResult(Of SByte)
```

**VB Usage**<br />
``` VB Usage
Dim source As Byte()
Dim returnValue As UnpackingResult(Of SByte)

returnValue = Unpacking.UnpackSByte(source)
```

**C++**<br />
``` C++
public:
[CLSCompliantAttribute(false)]
static UnpackingResult<signed char> UnpackSByte(
	array<unsigned char>^ source
)
```

**F#**<br />
``` F#
[<CLSCompliantAttribute(false)>]
static member UnpackSByte : 
        source : byte[] -> UnpackingResult<sbyte> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a>[]<br />The byte array which contains Message Pack binary stream.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_UnpackingResult_1">UnpackingResult</a>(<a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">SByte</a>)<br />The <a href="T_MsgPack_UnpackingResult_1">UnpackingResult(T)</a> of <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">SByte</a> which contains unpacked <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">SByte</a> value and processed bytes count.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*source* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>*source* is empty.</td></tr><tr><td><a href="T_MsgPack_UnpackException">UnpackException</a></td><td>*source* is not valid MessagePack stream.</td></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>The unpacked result in the *source* is not compatible to <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">SByte</a>.</td></tr></table>

## Remarks

Invocation of this method is equivalant to call <a href="M_MsgPack_Unpacking_UnpackSByte_1">UnpackSByte(Byte[], Int32)</a> with `offset` is `0`.

When the type of packed value is not known, use <a href="M_MsgPack_Unpacking_UnpackObject">UnpackObject(Byte[])</a> instead.


## See Also


#### Reference
<a href="T_MsgPack_Unpacking">Unpacking Class</a><br /><a href="Overload_MsgPack_Unpacking_UnpackSByte">UnpackSByte Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />