# SerializerRepository.GetDefault Method (SerializationContext)
 

Gets the system default repository bound for specified context.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static SerializerRepository GetDefault(
	SerializationContext ownerContext
)
```

**VB**<br />
``` VB
Public Shared Function GetDefault ( 
	ownerContext As SerializationContext
) As SerializerRepository
```

**VB Usage**<br />
``` VB Usage
Dim ownerContext As SerializationContext
Dim returnValue As SerializerRepository

returnValue = SerializerRepository.GetDefault(ownerContext)
```

**C++**<br />
``` C++
public:
static SerializerRepository^ GetDefault(
	SerializationContext^ ownerContext
)
```

**F#**<br />
``` F#
static member GetDefault : 
        ownerContext : SerializationContext -> SerializerRepository 

```


#### Parameters
&nbsp;<dl><dt>ownerContext</dt><dd>Type: <a href="T_MsgPack_Serialization_SerializationContext">MsgPack.Serialization.SerializationContext</a><br />A <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which will be bound to default serializers.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_SerializerRepository">SerializerRepository</a><br />The system default repository. This value will not be `null`. Note that the repository is frozen.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*ownerContext* is `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerRepository">SerializerRepository Class</a><br /><a href="Overload_MsgPack_Serialization_SerializerRepository_GetDefault">GetDefault Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />