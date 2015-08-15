# MessagePackMemberAttribute Constructor 
 

Initializes a new instance of the <a href="T_MsgPack_Serialization_MessagePackMemberAttribute">MessagePackMemberAttribute</a> class.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackMemberAttribute(
	int id
)
```

**VB**<br />
``` VB
Public Sub New ( 
	id As Integer
)
```

**VB Usage**<br />
``` VB Usage
Dim id As Integer

Dim instance As New MessagePackMemberAttribute(id)
```

**C++**<br />
``` C++
public:
MessagePackMemberAttribute(
	int id
)
```

**F#**<br />
``` F#
new : 
        id : int -> MessagePackMemberAttribute
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />The ID of the member. This value cannot be negative and must be unique in the type.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackMemberAttribute">MessagePackMemberAttribute Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />