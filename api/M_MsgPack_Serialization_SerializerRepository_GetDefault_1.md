# SerializerRepository.GetDefault Method (PackerCompatibilityOptions)
 

**Note: This API is now obsolete.**

Gets the system default repository bound to default context.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use GetDefault()")]
public static SerializerRepository GetDefault(
	PackerCompatibilityOptions packerCompatibilityOptions
)
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use GetDefault()")>
Public Shared Function GetDefault ( 
	packerCompatibilityOptions As PackerCompatibilityOptions
) As SerializerRepository
```

**VB Usage**<br />
``` VB Usage
Dim packerCompatibilityOptions As PackerCompatibilityOptions
Dim returnValue As SerializerRepository

returnValue = SerializerRepository.GetDefault(packerCompatibilityOptions)
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"Use GetDefault()")]
static SerializerRepository^ GetDefault(
	PackerCompatibilityOptions packerCompatibilityOptions
)
```

**F#**<br />
``` F#
[<ObsoleteAttribute("Use GetDefault()")>]
static member GetDefault : 
        packerCompatibilityOptions : PackerCompatibilityOptions -> SerializerRepository 

```


#### Parameters
&nbsp;<dl><dt>packerCompatibilityOptions</dt><dd>Type: <a href="T_MsgPack_PackerCompatibilityOptions">MsgPack.PackerCompatibilityOptions</a><br />Not used.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_SerializerRepository">SerializerRepository</a><br />The system default repository. This value will not be `null`. Note that the repository is frozen.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerRepository">SerializerRepository Class</a><br /><a href="Overload_MsgPack_Serialization_SerializerRepository_GetDefault">GetDefault Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />