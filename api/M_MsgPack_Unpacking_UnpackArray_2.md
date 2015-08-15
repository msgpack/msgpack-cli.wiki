# Unpacking.UnpackArray Method (Stream)
 

Unpacks the array value from the specified <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static IList<MessagePackObject> UnpackArray(
	Stream source
)
```

**VB**<br />
``` VB
Public Shared Function UnpackArray ( 
	source As Stream
) As IList(Of MessagePackObject)
```

**VB Usage**<br />
``` VB Usage
Dim source As Stream
Dim returnValue As IList(Of MessagePackObject)

returnValue = Unpacking.UnpackArray(source)
```

**C++**<br />
``` C++
public:
static IList<MessagePackObject>^ UnpackArray(
	Stream^ source
)
```

**F#**<br />
``` F#
static member UnpackArray : 
        source : Stream -> IList<MessagePackObject> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">System.IO.Stream</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> which contains Message Pack binary stream.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_self">IList</a>(<a href="T_MsgPack_MessagePackObject">MessagePackObject</a>)<br />The unpacked the array value.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*source* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>The CanRead of *source* is `false`.</td></tr><tr><td><a href="T_MsgPack_UnpackException">UnpackException</a></td><td>*source* is not valid MessagePack stream. Note that the state of *source* will be unpredictable espicially it is not seekable.</td></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>The unpacked result in the *source* is not compatible to <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_self">IList(T)</a>. Note that the state of *source* will be unpredictable espicially it is not seekable.</td></tr><tr><td><a href="T_MsgPack_MessageNotSupportedException">MessageNotSupportedException</a></td><td>The items count of the underlying collection body is over <a href="http://msdn2.microsoft.com/en-us/library/92chhbf3" target="_self">MaxValue</a>.</td></tr></table>

## Remarks

The processed bytes count can be calculated via Position of *source* when the CanSeek is `true`.

When the type of packed value is not known, use <a href="M_MsgPack_Unpacking_UnpackObject_2">UnpackObject(Stream)</a> instead.


## See Also


#### Reference
<a href="T_MsgPack_Unpacking">Unpacking Class</a><br /><a href="Overload_MsgPack_Unpacking_UnpackArray">UnpackArray Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />