# ResolveSerializerEventArgs.SetSerializer(*T*) Method 
 

Sets the serializer instance which can handle <a href="P_MsgPack_Serialization_ResolveSerializerEventArgs_TargetType">TargetType</a> type instance correctly.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public void SetSerializer<T>(
	MessagePackSerializer<T> foundSerializer
)

```

**VB**<br />
``` VB
Public Sub SetSerializer(Of T) ( 
	foundSerializer As MessagePackSerializer(Of T)
)
```

**VB Usage**<br />
``` VB Usage
Dim instance As ResolveSerializerEventArgs
Dim foundSerializer As MessagePackSerializer(Of T)

instance.SetSerializer(foundSerializer)
```

**C++**<br />
``` C++
public:
generic<typename T>
void SetSerializer(
	MessagePackSerializer<T>^ foundSerializer
)
```

**F#**<br />
``` F#
member SetSerializer : 
        foundSerializer : MessagePackSerializer<'T> -> unit 

```


#### Parameters
&nbsp;<dl><dt>foundSerializer</dt><dd>Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MsgPack.Serialization.MessagePackSerializer</a>(*T*)<br />The serializer instance which can handle <a href="P_MsgPack_Serialization_ResolveSerializerEventArgs_TargetType">TargetType</a> type instance correctly; `null` when you cannot provide appropriate serializer instance.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:MsgPack.Serialization.ResolveSerializerEventArgs.SetSerializer``1(MsgPack.Serialization.MessagePackSerializer{``0})"\]</dd></dl>

## Remarks
If you decide to delegate serializer generation to MessagePack for CLI infrastructure, do not call this method in your event handler or specify `null` for *foundSerializer*.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_ResolveSerializerEventArgs">ResolveSerializerEventArgs Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />