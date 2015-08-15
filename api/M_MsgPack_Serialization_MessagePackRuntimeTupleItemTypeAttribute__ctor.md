# MessagePackRuntimeTupleItemTypeAttribute Constructor 
 

Initializes a new instance of the <a href="T_MsgPack_Serialization_MessagePackKnownTupleItemTypeAttribute">MessagePackKnownTupleItemTypeAttribute</a> class.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackRuntimeTupleItemTypeAttribute(
	int itemNumber
)
```

**VB**<br />
``` VB
Public Sub New ( 
	itemNumber As Integer
)
```

**VB Usage**<br />
``` VB Usage
Dim itemNumber As Integer

Dim instance As New MessagePackRuntimeTupleItemTypeAttribute(itemNumber)
```

**C++**<br />
``` C++
public:
MessagePackRuntimeTupleItemTypeAttribute(
	int itemNumber
)
```

**F#**<br />
``` F#
new : 
        itemNumber : int -> MessagePackRuntimeTupleItemTypeAttribute
```


#### Parameters
&nbsp;<dl><dt>itemNumber</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />The 1-based target item number of the tuple. The attribute which has invalid value should be ignored.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackRuntimeTupleItemTypeAttribute">MessagePackRuntimeTupleItemTypeAttribute Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />