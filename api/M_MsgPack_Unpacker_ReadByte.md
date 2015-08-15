# Unpacker.ReadByte Method 
 

Reads next <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> value from current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[CLSCompliantAttribute(false)]
public virtual bool ReadByte(
	out byte result
)
```

**VB**<br />
``` VB
<CLSCompliantAttribute(false)>
Public Overridable Function ReadByte ( 
	<OutAttribute> ByRef result As Byte
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim result As Byte
Dim returnValue As Boolean

returnValue = instance.ReadByte(result)
```

**C++**<br />
``` C++
public:
[CLSCompliantAttribute(false)]
virtual bool ReadByte(
	[OutAttribute] unsigned char% result
)
```

**F#**<br />
``` F#
[<CLSCompliantAttribute(false)>]
abstract ReadByte : 
        result : byte byref -> bool 
[<CLSCompliantAttribute(false)>]
override ReadByte : 
        result : byte byref -> bool 
```


#### Parameters
&nbsp;<dl><dt>result</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> value read from current stream to be stored when operation is succeeded.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if expected value was read from stream; `false` if no more data on the stream. Note that this method throws exception for unexpected state. See exceptions section.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_MsgPack_InvalidMessagePackStreamException">InvalidMessagePackStreamException</a></td><td>Cannot read a value because the underlying stream unexpectedly ends.</td></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>A value read from data source is not compatible for the <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> type.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />