# MessagePackObject&nbsp;Implicit Conversion (Double to MessagePackObject)
 

Convert <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_self">Double</a>instance to <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> instance.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static implicit operator MessagePackObject (
	double value
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	value As Double
) As MessagePackObject
```

**VB Usage**<br />
``` VB Usage
Dim input As Double
Dim output As MessagePackObject

output = CType(input, MessagePackObject)
```

**C++**<br />
``` C++
static implicit operator MessagePackObject (
	double value
)
```

**F#**<br />
``` F#

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_self">System.Double</a><br /><a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_self">Double</a> instance.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_MessagePackObject">MessagePackObject</a><br /><a href="T_MsgPack_MessagePackObject">MessagePackObject</a> instance corresponds to *value*.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="Overload_MsgPack_MessagePackObject_op_Implicit">Implicit Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />