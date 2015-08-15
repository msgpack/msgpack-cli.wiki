# Unpacker.ReadBoolean Method 
 

Reads next <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a> value from current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[CLSCompliantAttribute(false)]
public virtual bool ReadBoolean(
	out bool result
)
```

**VB**<br />
``` VB
<CLSCompliantAttribute(false)>
Public Overridable Function ReadBoolean ( 
	<OutAttribute> ByRef result As Boolean
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim result As Boolean
Dim returnValue As Boolean

returnValue = instance.ReadBoolean(result)
```

**C++**<br />
``` C++
public:
[CLSCompliantAttribute(false)]
virtual bool ReadBoolean(
	[OutAttribute] bool% result
)
```

**F#**<br />
``` F#
[<CLSCompliantAttribute(false)>]
abstract ReadBoolean : 
        result : bool byref -> bool 
[<CLSCompliantAttribute(false)>]
override ReadBoolean : 
        result : bool byref -> bool 
```


#### Parameters
&nbsp;<dl><dt>result</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">System.Boolean</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a> value read from current stream to be stored when operation is succeeded.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if expected value was read from stream; `false` if no more data on the stream. Note that this method throws exception for unexpected state. See exceptions section.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_MsgPack_InvalidMessagePackStreamException">InvalidMessagePackStreamException</a></td><td>Cannot read a value because the underlying stream unexpectedly ends.</td></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>A value read from data source is not compatible for the <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a> type.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />