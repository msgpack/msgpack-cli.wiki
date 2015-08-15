# Unpacking.UnpackArray Method (Byte[], Int32)
 

Unpacks the array from the specified byte array.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static UnpackingResult<IList<MessagePackObject>> UnpackArray(
	byte[] source,
	int offset
)
```

**VB**<br />
``` VB
Public Shared Function UnpackArray ( 
	source As Byte(),
	offset As Integer
) As UnpackingResult(Of IList(Of MessagePackObject))
```

**VB Usage**<br />
``` VB Usage
Dim source As Byte()
Dim offset As Integer
Dim returnValue As UnpackingResult(Of IList(Of MessagePackObject))

returnValue = Unpacking.UnpackArray(source, 
	offset)
```

**C++**<br />
``` C++
public:
static UnpackingResult<IList<MessagePackObject>^> UnpackArray(
	array<unsigned char>^ source, 
	int offset
)
```

**F#**<br />
``` F#
static member UnpackArray : 
        source : byte[] * 
        offset : int -> UnpackingResult<IList<MessagePackObject>> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a>[]<br />The byte array which contains Message Pack binary stream.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />The offset to be unpacking start with.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_UnpackingResult_1">UnpackingResult</a>(<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_self">IList</a>(<a href="T_MsgPack_MessagePackObject">MessagePackObject</a>))<br />The <a href="T_MsgPack_UnpackingResult_1">UnpackingResult(T)</a> of <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_self">IList(T)</a> which contains unpacked the array and processed bytes count.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*source* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>*source* is empty. Or, the length of *source* is not grator than *offset*.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_self">ArgumentOutOfRangeException</a></td><td>*offset* is negative value.</td></tr><tr><td><a href="T_MsgPack_UnpackException">UnpackException</a></td><td>*source* is not valid MessagePack stream.</td></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>The unpacked result in the *source* is not compatible to <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_self">IList(T)</a>.</td></tr><tr><td><a href="T_MsgPack_MessageNotSupportedException">MessageNotSupportedException</a></td><td>The items count of the underlying collection body is over <a href="http://msdn2.microsoft.com/en-us/library/92chhbf3" target="_self">MaxValue</a>.</td></tr></table>

## Remarks
When the type of packed value is not known, use <a href="M_MsgPack_Unpacking_UnpackObject_1">UnpackObject(Byte[], Int32)</a> instead.

## See Also


#### Reference
<a href="T_MsgPack_Unpacking">Unpacking Class</a><br /><a href="Overload_MsgPack_Unpacking_UnpackArray">UnpackArray Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />