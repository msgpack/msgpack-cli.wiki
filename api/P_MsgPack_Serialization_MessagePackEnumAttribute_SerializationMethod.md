# MessagePackEnumAttribute.SerializationMethod Property 
 

Gets or sets the default serialization method for this enum type.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public EnumSerializationMethod SerializationMethod { get; set; }
```

**VB**<br />
``` VB
Public Property SerializationMethod As EnumSerializationMethod
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackEnumAttribute
Dim value As EnumSerializationMethod

value = instance.SerializationMethod

instance.SerializationMethod = value
```

**C++**<br />
``` C++
public:
property EnumSerializationMethod SerializationMethod {
	EnumSerializationMethod get ();
	void set (EnumSerializationMethod value);
}
```

**F#**<br />
``` F#
member SerializationMethod : EnumSerializationMethod with get, set

```


#### Property Value
Type: <a href="T_MsgPack_Serialization_EnumSerializationMethod">EnumSerializationMethod</a><br />The default serialization method for this enum type. Note that the method for individual enum typed members will be overrided with <a href="T_MsgPack_Serialization_MessagePackEnumMemberAttribute">MessagePackEnumMemberAttribute</a>.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackEnumAttribute">MessagePackEnumAttribute Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />