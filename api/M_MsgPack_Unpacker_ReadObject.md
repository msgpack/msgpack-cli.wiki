# Unpacker.ReadObject Method 
 

Reads next value from current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public virtual bool ReadObject(
	out MessagePackObject result
)
```

**VB**<br />
``` VB
Public Overridable Function ReadObject ( 
	<OutAttribute> ByRef result As MessagePackObject
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim result As MessagePackObject
Dim returnValue As Boolean

returnValue = instance.ReadObject(result)
```

**C++**<br />
``` C++
public:
virtual bool ReadObject(
	[OutAttribute] MessagePackObject% result
)
```

**F#**<br />
``` F#
abstract ReadObject : 
        result : MessagePackObject byref -> bool 
override ReadObject : 
        result : MessagePackObject byref -> bool 
```


#### Parameters
&nbsp;<dl><dt>result</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a><br />The <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> which represents a value read from current stream to be stored when operation is succeeded.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if expected value was read from stream; `false` if no more data on the stream. Note that this method throws exception for unexpected state. See exceptions section.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_MsgPack_InvalidMessagePackStreamException">InvalidMessagePackStreamException</a></td><td>Cannot read a value because the underlying stream unexpectedly ends.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />