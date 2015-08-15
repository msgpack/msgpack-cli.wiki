# MessagePackSerializer(*T*).OwnerContext Property 
 

Gets a <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which owns this serializer.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected SerializationContext OwnerContext { get; }
```

**VB**<br />
``` VB
Protected ReadOnly Property OwnerContext As SerializationContext
	Get
```

**VB Usage**<br />
``` VB Usage
Dim value As SerializationContext

value = Me.OwnerContext

```

**C++**<br />
``` C++
protected:
property SerializationContext^ OwnerContext {
	SerializationContext^ get ();
}
```

**F#**<br />
``` F#
member OwnerContext : SerializationContext with get

```


#### Property Value
Type: <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a><br />A <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which owns this serializer.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T) Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />