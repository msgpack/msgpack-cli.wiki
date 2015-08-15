# Unpacker.ReadNullableInt16 Method 
 

Reads next nullable <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_self">Int16</a> value from current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[CLSCompliantAttribute(false)]
public virtual bool ReadNullableInt16(
	out Nullable<short> result
)
```

**VB**<br />
``` VB
<CLSCompliantAttribute(false)>
Public Overridable Function ReadNullableInt16 ( 
	<OutAttribute> ByRef result As Nullable(Of Short)
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim result As Nullable(Of Short)
Dim returnValue As Boolean

returnValue = instance.ReadNullableInt16(result)
```

**C++**<br />
``` C++
public:
[CLSCompliantAttribute(false)]
virtual bool ReadNullableInt16(
	[OutAttribute] Nullable<short>% result
)
```

**F#**<br />
``` F#
[<CLSCompliantAttribute(false)>]
abstract ReadNullableInt16 : 
        result : Nullable<int16> byref -> bool 
[<CLSCompliantAttribute(false)>]
override ReadNullableInt16 : 
        result : Nullable<int16> byref -> bool 
```


#### Parameters
&nbsp;<dl><dt>result</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_self">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_self">Int16</a>)<br />\[Missing <param name="result"/> documentation for "M:MsgPack.Unpacker.ReadNullableInt16(System.Nullable{System.Int16}@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />The nullable <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_self">Int16</a> value read from current data source successfully.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_MsgPack_InvalidMessagePackStreamException">InvalidMessagePackStreamException</a></td><td>Cannot read a value because the underlying stream unexpectedly ends.</td></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>A value read from data source is not compatible for the nullable <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_self">Int16</a> type.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />