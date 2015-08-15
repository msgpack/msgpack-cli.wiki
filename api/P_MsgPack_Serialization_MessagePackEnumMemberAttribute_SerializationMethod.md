# MessagePackEnumMemberAttribute.SerializationMethod Property 
 

Gets or sets the default serialization method for this enum typed member.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public EnumMemberSerializationMethod SerializationMethod { get; set; }
```

**VB**<br />
``` VB
Public Property SerializationMethod As EnumMemberSerializationMethod
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackEnumMemberAttribute
Dim value As EnumMemberSerializationMethod

value = instance.SerializationMethod

instance.SerializationMethod = value
```

**C++**<br />
``` C++
public:
property EnumMemberSerializationMethod SerializationMethod {
	EnumMemberSerializationMethod get ();
	void set (EnumMemberSerializationMethod value);
}
```

**F#**<br />
``` F#
member SerializationMethod : EnumMemberSerializationMethod with get, set

```


#### Property Value
Type: <a href="T_MsgPack_Serialization_EnumMemberSerializationMethod">EnumMemberSerializationMethod</a><br />The default serialization method for this enum typed member. Note that the method for the enum type will be overrided with this.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackEnumMemberAttribute">MessagePackEnumMemberAttribute Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />