# MessagePackKnownCollectionItemTypeAttribute Constructor 
 

Initializes a new instance of the <a href="T_MsgPack_Serialization_MessagePackKnownCollectionItemTypeAttribute">MessagePackKnownCollectionItemTypeAttribute</a> class.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackKnownCollectionItemTypeAttribute(
	string typeCode,
	Type bindingType
)
```

**VB**<br />
``` VB
Public Sub New ( 
	typeCode As String,
	bindingType As Type
)
```

**VB Usage**<br />
``` VB Usage
Dim typeCode As String
Dim bindingType As Type

Dim instance As New MessagePackKnownCollectionItemTypeAttribute(typeCode, 
	bindingType)
```

**C++**<br />
``` C++
public:
MessagePackKnownCollectionItemTypeAttribute(
	String^ typeCode, 
	Type^ bindingType
)
```

**F#**<br />
``` F#
new : 
        typeCode : string * 
        bindingType : Type -> MessagePackKnownCollectionItemTypeAttribute
```


#### Parameters
&nbsp;<dl><dt>typeCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">System.String</a><br />A string type code to be bound.</dd><dt>bindingType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />The binding <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">Type</a> for *typeCode*.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackKnownCollectionItemTypeAttribute">MessagePackKnownCollectionItemTypeAttribute Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />