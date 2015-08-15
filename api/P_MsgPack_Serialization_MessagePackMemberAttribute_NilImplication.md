# MessagePackMemberAttribute.NilImplication Property 
 

Gets or sets the implication of the nil value.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public NilImplication NilImplication { get; set; }
```

**VB**<br />
``` VB
Public Property NilImplication As NilImplication
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackMemberAttribute
Dim value As NilImplication

value = instance.NilImplication

instance.NilImplication = value
```

**C++**<br />
``` C++
public:
property NilImplication NilImplication {
	NilImplication get ();
	void set (NilImplication value);
}
```

**F#**<br />
``` F#
member NilImplication : NilImplication with get, set

```


#### Property Value
Type: <a href="T_MsgPack_Serialization_NilImplication">NilImplication</a><br />The implication of the nil value. Default value is MemberDefault.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackMemberAttribute">MessagePackMemberAttribute Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />