# SerializerRepository.GetDefault Method 
 

Gets the system default repository bound to default context.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static SerializerRepository GetDefault()
```

**VB**<br />
``` VB
Public Shared Function GetDefault As SerializerRepository
```

**VB Usage**<br />
``` VB Usage
Dim returnValue As SerializerRepository

returnValue = SerializerRepository.GetDefault()
```

**C++**<br />
``` C++
public:
static SerializerRepository^ GetDefault()
```

**F#**<br />
``` F#
static member GetDefault : unit -> SerializerRepository 

```


#### Return Value
Type: <a href="T_MsgPack_Serialization_SerializerRepository">SerializerRepository</a><br />The system default repository. This value will not be `null`. Note that the repository is frozen.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerRepository">SerializerRepository Class</a><br /><a href="Overload_MsgPack_Serialization_SerializerRepository_GetDefault">GetDefault Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />