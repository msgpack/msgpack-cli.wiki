# SerializerAssemblyGenerationConfiguration.EnumSerializationMethod Property 
 

Gets or sets the default enum serialization method for generating enum type serializers.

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
Dim instance As SerializerAssemblyGenerationConfiguration
Dim value As EnumSerializationMethod

value = instance.EnumSerializationMethod

instance.EnumSerializationMethod = value
```

**C++**<br />
``` C++
public:
virtual property EnumSerializationMethod EnumSerializationMethod {
	EnumSerializationMethod get () sealed;
	void set (EnumSerializationMethod value) sealed;
}
```

**F#**<br />
``` F#
abstract EnumSerializationMethod : EnumSerializationMethod with get, set
override EnumSerializationMethod : EnumSerializationMethod with get, set
```


#### Property Value
Type: <a href="T_MsgPack_Serialization_EnumSerializationMethod">EnumSerializationMethod</a><br />A value of EnumSerializationMethod.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_self">ArgumentOutOfRangeException</a></td><td>Specified value is not valid EnumSerializationMethod.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerAssemblyGenerationConfiguration">SerializerAssemblyGenerationConfiguration Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />