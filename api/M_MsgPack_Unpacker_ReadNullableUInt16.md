# Unpacker.ReadNullableUInt16 Method 
 

Reads next nullable <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_self">UInt16</a> value from current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[CLSCompliantAttribute(false)]
public virtual bool ReadNullableUInt16(
	out Nullable<ushort> result
)
```

**VB**<br />
``` VB
<CLSCompliantAttribute(false)>
Public Overridable Function ReadNullableUInt16 ( 
	<OutAttribute> ByRef result As Nullable(Of UShort)
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim result As Nullable(Of UShort)
Dim returnValue As Boolean

returnValue = instance.ReadNullableUInt16(result)
```

**C++**<br />
``` C++
public:
[CLSCompliantAttribute(false)]
virtual bool ReadNullableUInt16(
	[OutAttribute] Nullable<unsigned short>% result
)
```

**F#**<br />
``` F#
[<CLSCompliantAttribute(false)>]
abstract ReadNullableUInt16 : 
        result : Nullable<uint16> byref -> bool 
[<CLSCompliantAttribute(false)>]
override ReadNullableUInt16 : 
        result : Nullable<uint16> byref -> bool 
```


#### Parameters
&nbsp;<dl><dt>result</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_self">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_self">UInt16</a>)<br />\[Missing <param name="result"/> documentation for "M:MsgPack.Unpacker.ReadNullableUInt16(System.Nullable{System.UInt16}@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />The nullable <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_self">UInt16</a> value read from current data source successfully.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_MsgPack_InvalidMessagePackStreamException">InvalidMessagePackStreamException</a></td><td>Cannot read a value because the underlying stream unexpectedly ends.</td></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>A value read from data source is not compatible for the nullable <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_self">UInt16</a> type.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />