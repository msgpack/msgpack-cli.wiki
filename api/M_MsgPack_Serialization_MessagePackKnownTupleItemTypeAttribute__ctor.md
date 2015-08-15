# MessagePackKnownTupleItemTypeAttribute Constructor 
 

Initializes a new instance of the <a href="T_MsgPack_Serialization_MessagePackKnownTupleItemTypeAttribute">MessagePackKnownTupleItemTypeAttribute</a> class.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackKnownTupleItemTypeAttribute(
	int itemNumber,
	string typeCode,
	Type bindingType
)
```

**VB**<br />
``` VB
Public Sub New ( 
	itemNumber As Integer,
	typeCode As String,
	bindingType As Type
)
```

**VB Usage**<br />
``` VB Usage
Dim itemNumber As Integer
Dim typeCode As String
Dim bindingType As Type

Dim instance As New MessagePackKnownTupleItemTypeAttribute(itemNumber, 
	typeCode, bindingType)
```

**C++**<br />
``` C++
public:
MessagePackKnownTupleItemTypeAttribute(
	int itemNumber, 
	String^ typeCode, 
	Type^ bindingType
)
```

**F#**<br />
``` F#
new : 
        itemNumber : int * 
        typeCode : string * 
        bindingType : Type -> MessagePackKnownTupleItemTypeAttribute
```


#### Parameters
&nbsp;<dl><dt>itemNumber</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />The 1-based target item number of the tuple. The attribute which has invalid value should be ignored.</dd><dt>typeCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">System.String</a><br />A string type code to be bound.</dd><dt>bindingType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />The binding <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">Type</a> for *typeCode*.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackKnownTupleItemTypeAttribute">MessagePackKnownTupleItemTypeAttribute Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />