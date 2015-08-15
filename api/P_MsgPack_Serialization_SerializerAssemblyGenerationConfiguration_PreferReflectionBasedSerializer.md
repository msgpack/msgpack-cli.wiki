# SerializerAssemblyGenerationConfiguration.PreferReflectionBasedSerializer Property 
 

Gets or sets a value indicating whether prefer reflection based collection serializers instead of dyhnamic generated serializers.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool PreferReflectionBasedSerializer { get; set; }
```

**VB**<br />
``` VB
Public Property PreferReflectionBasedSerializer As Boolean
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerAssemblyGenerationConfiguration
Dim value As Boolean

value = instance.PreferReflectionBasedSerializer

instance.PreferReflectionBasedSerializer = value
```

**C++**<br />
``` C++
public:
virtual property bool PreferReflectionBasedSerializer {
	bool get () sealed;
	void set (bool value) sealed;
}
```

**F#**<br />
``` F#
abstract PreferReflectionBasedSerializer : bool with get, set
override PreferReflectionBasedSerializer : bool with get, set
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if prefer reflection based collection serializers instead of dyhnamic generated serializers; otherwise, `false`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerAssemblyGenerationConfiguration">SerializerAssemblyGenerationConfiguration Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />