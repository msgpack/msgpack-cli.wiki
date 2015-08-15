# SerializerRepository.Default Property 
 

**Note: This API is now obsolete.**

Gets the system default repository bound to default context.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use GetDefault()")]
public static SerializerRepository Default { get; }
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use GetDefault()")>
Public Shared ReadOnly Property Default As SerializerRepository
	Get
```

**VB Usage**<br />
``` VB Usage
Dim value As SerializerRepository

value = SerializerRepository.Default

```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"Use GetDefault()")]
static property SerializerRepository^ Default {
	SerializerRepository^ get ();
}
```

**F#**<br />
``` F#
[<ObsoleteAttribute("Use GetDefault()")>]
static member Default : SerializerRepository with get

```


#### Property Value
Type: <a href="T_MsgPack_Serialization_SerializerRepository">SerializerRepository</a><br />The system default repository. This value will not be `null`. Note that the repository is frozen.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerRepository">SerializerRepository Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />