# SerializationContext.EnumSerializationMethod Property 
 

Gets or sets the EnumSerializationMethod to determine default serialization strategy of enum types.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public EnumSerializationMethod EnumSerializationMethod { get; set; }
```

**VB**<br />
``` VB
Public Property EnumSerializationMethod As EnumSerializationMethod
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializationContext
Dim value As EnumSerializationMethod

value = instance.EnumSerializationMethod

instance.EnumSerializationMethod = value
```

**C++**<br />
``` C++
public:
property EnumSerializationMethod EnumSerializationMethod {
	EnumSerializationMethod get ();
	void set (EnumSerializationMethod value);
}
```

**F#**<br />
``` F#
member EnumSerializationMethod : EnumSerializationMethod with get, set

```


#### Property Value
Type: <a href="T_MsgPack_Serialization_EnumSerializationMethod">EnumSerializationMethod</a><br />The EnumSerializationMethod to determine default serialization strategy of enum types.

## Remarks
A serialization strategy for specific <strong>member</strong> is determined as following: If the member is marked with <a href="T_MsgPack_Serialization_MessagePackEnumMemberAttribute">MessagePackEnumMemberAttribute</a> and its value is not <a href="T_MsgPack_Serialization_EnumMemberSerializationMethod">Default</a>, then it will be used.Otherwise, if the enum type itself is marked with <a href="T_MsgPack_Serialization_MessagePackEnumAttribute">MessagePackEnumAttribute</a>, then it will be used.Otherwise, the value of this property will be used. Note that the default value of this property is ByName, it is not size efficient but tolerant to unexpected enum definition change.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationContext">SerializationContext Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />