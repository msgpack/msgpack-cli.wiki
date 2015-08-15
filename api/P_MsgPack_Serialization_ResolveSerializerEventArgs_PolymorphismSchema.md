# ResolveSerializerEventArgs.PolymorphismSchema Property 
 

Gets the PolymorphismSchema which represents polymorphism information for the current member.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public PolymorphismSchema PolymorphismSchema { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property PolymorphismSchema As PolymorphismSchema
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As ResolveSerializerEventArgs
Dim value As PolymorphismSchema

value = instance.PolymorphismSchema

```

**C++**<br />
``` C++
public:
property PolymorphismSchema^ PolymorphismSchema {
	PolymorphismSchema^ get ();
}
```

**F#**<br />
``` F#
member PolymorphismSchema : PolymorphismSchema with get

```


#### Property Value
Type: <a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema</a><br />The PolymorphismSchema which represents polymorphism information for the current member. This value will not be `null`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_ResolveSerializerEventArgs">ResolveSerializerEventArgs Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />