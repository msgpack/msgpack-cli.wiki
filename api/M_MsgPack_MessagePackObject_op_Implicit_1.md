# MessagePackObject&nbsp;Implicit Conversion (MessagePackObject[] to MessagePackObject)
 

Convert <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>[] instance to <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> instance.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static implicit operator MessagePackObject (
	MessagePackObject[] value
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	value As MessagePackObject()
) As MessagePackObject
```

**VB Usage**<br />
``` VB Usage
Dim input As MessagePackObject()
Dim output As MessagePackObject

output = CType(input, MessagePackObject)
```

**C++**<br />
``` C++
static implicit operator MessagePackObject (
	array<MessagePackObject>^ value
)
```

**F#**<br />
``` F#

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a>[]<br /><a href="T_MsgPack_MessagePackObject">MessagePackObject</a>[] instance.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_MessagePackObject">MessagePackObject</a><br /><a href="T_MsgPack_MessagePackObject">MessagePackObject</a> instance corresponds to *value*.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="Overload_MsgPack_MessagePackObject_op_Implicit">Implicit Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />