# Unpacker.ReadNullableByte Method 
 

Reads next nullable <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> value from current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[CLSCompliantAttribute(false)]
public virtual bool ReadNullableByte(
	out Nullable<byte> result
)
```

**VB**<br />
``` VB
<CLSCompliantAttribute(false)>
Public Overridable Function ReadNullableByte ( 
	<OutAttribute> ByRef result As Nullable(Of Byte)
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim result As Nullable(Of Byte)
Dim returnValue As Boolean

returnValue = instance.ReadNullableByte(result)
```

**C++**<br />
``` C++
public:
[CLSCompliantAttribute(false)]
virtual bool ReadNullableByte(
	[OutAttribute] Nullable<unsigned char>% result
)
```

**F#**<br />
``` F#
[<CLSCompliantAttribute(false)>]
abstract ReadNullableByte : 
        result : Nullable<byte> byref -> bool 
[<CLSCompliantAttribute(false)>]
override ReadNullableByte : 
        result : Nullable<byte> byref -> bool 
```


#### Parameters
&nbsp;<dl><dt>result</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_self">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>)<br />\[Missing <param name="result"/> documentation for "M:MsgPack.Unpacker.ReadNullableByte(System.Nullable{System.Byte}@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />The nullable <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> value read from current data source successfully.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_MsgPack_InvalidMessagePackStreamException">InvalidMessagePackStreamException</a></td><td>Cannot read a value because the underlying stream unexpectedly ends.</td></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>A value read from data source is not compatible for the nullable <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> type.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />