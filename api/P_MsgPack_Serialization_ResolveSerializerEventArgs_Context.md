# ResolveSerializerEventArgs.Context Property 
 

Gets the <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which raises this event.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public SerializationContext Context { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Context As SerializationContext
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As ResolveSerializerEventArgs
Dim value As SerializationContext

value = instance.Context

```

**C++**<br />
``` C++
public:
property SerializationContext^ Context {
	SerializationContext^ get ();
}
```

**F#**<br />
``` F#
member Context : SerializationContext with get

```


#### Property Value
Type: <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a><br />The <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which raises this event. This value will not be `null`.

## Remarks
A `sender` parameter of the event handler has same instance for this.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_ResolveSerializerEventArgs">ResolveSerializerEventArgs Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />