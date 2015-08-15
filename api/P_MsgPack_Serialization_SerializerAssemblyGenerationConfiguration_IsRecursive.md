# SerializerAssemblyGenerationConfiguration.IsRecursive Property 
 

Gets or sets a value indicating whether recursively generates dependent types which do not have built-in serializer or not.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool IsRecursive { get; set; }
```

**VB**<br />
``` VB
Public Property IsRecursive As Boolean
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerAssemblyGenerationConfiguration
Dim value As Boolean

value = instance.IsRecursive

instance.IsRecursive = value
```

**C++**<br />
``` C++
public:
virtual property bool IsRecursive {
	bool get () sealed;
	void set (bool value) sealed;
}
```

**F#**<br />
``` F#
abstract IsRecursive : bool with get, set
override IsRecursive : bool with get, set
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if recursively generates dependent types which do not have built-in serializer; otherwise, `false`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerAssemblyGenerationConfiguration">SerializerAssemblyGenerationConfiguration Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />