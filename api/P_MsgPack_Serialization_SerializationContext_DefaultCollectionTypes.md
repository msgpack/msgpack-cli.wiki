# SerializationContext.DefaultCollectionTypes Property 
 

Gets the default collection types.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public DefaultConcreteTypeRepository DefaultCollectionTypes { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property DefaultCollectionTypes As DefaultConcreteTypeRepository
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializationContext
Dim value As DefaultConcreteTypeRepository

value = instance.DefaultCollectionTypes

```

**C++**<br />
``` C++
public:
property DefaultConcreteTypeRepository^ DefaultCollectionTypes {
	DefaultConcreteTypeRepository^ get ();
}
```

**F#**<br />
``` F#
member DefaultCollectionTypes : DefaultConcreteTypeRepository with get

```


#### Property Value
Type: <a href="T_MsgPack_Serialization_DefaultConcreteTypeRepository">DefaultConcreteTypeRepository</a><br />The default collection types. This value will not be `null`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationContext">SerializationContext Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />