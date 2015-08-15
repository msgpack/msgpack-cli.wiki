# SerializerAssemblyGenerationConfiguration.SerializationMethod Property 
 

Gets or sets the serialization method to pack object.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public SerializationMethod SerializationMethod { get; set; }
```

**VB**<br />
``` VB
Public Property SerializationMethod As SerializationMethod
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerAssemblyGenerationConfiguration
Dim value As SerializationMethod

value = instance.SerializationMethod

instance.SerializationMethod = value
```

**C++**<br />
``` C++
public:
virtual property SerializationMethod SerializationMethod {
	SerializationMethod get () sealed;
	void set (SerializationMethod value) sealed;
}
```

**F#**<br />
``` F#
abstract SerializationMethod : SerializationMethod with get, set
override SerializationMethod : SerializationMethod with get, set
```


#### Property Value
Type: <a href="T_MsgPack_Serialization_SerializationMethod">SerializationMethod</a><br />A value of SerializationMethod.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_self">ArgumentOutOfRangeException</a></td><td>Specified value is not valid SerializationMethod.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerAssemblyGenerationConfiguration">SerializerAssemblyGenerationConfiguration Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />