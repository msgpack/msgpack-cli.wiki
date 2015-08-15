# MessagePackObject&nbsp;Explicit Conversion (MessagePackObject to Int64)
 

Convert this instance to <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a> instance.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static explicit operator long (
	MessagePackObject value
)
```

**VB**<br />
``` VB
Public Shared Narrowing Operator CType ( 
	value As MessagePackObject
) As Long
```

**VB Usage**<br />
``` VB Usage
Dim input As MessagePackObject
Dim output As Long

output = CType(input, Long)
```

**C++**<br />
``` C++
static explicit operator long long (
	MessagePackObject value
)
```

**F#**<br />
``` F#

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a><br /><a href="T_MsgPack_MessagePackObject">MessagePackObject</a> instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a><br /><a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a> instance corresponds to *value*.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="Overload_MsgPack_MessagePackObject_op_Explicit">Explicit Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />