# MessagePackSerializer.Create(*T*) Method 
 

**Note: This API is now obsolete.**

Creates new <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> instance with <a href="P_MsgPack_Serialization_SerializationContext_Default">Default</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use Get<T>() instead.")]
public static MessagePackSerializer<T> Create<T>()

```

**VB**<br />
``` VB
<ObsoleteAttribute("Use Get<T>() instead.")>
Public Shared Function Create(Of T) As MessagePackSerializer(Of T)
```

**VB Usage**<br />
``` VB Usage
Dim returnValue As MessagePackSerializer(Of T)

returnValue = MessagePackSerializer.Create()
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"Use Get<T>() instead.")]
generic<typename T>
static MessagePackSerializer<T>^ Create()
```

**F#**<br />
``` F#
[<ObsoleteAttribute("Use Get<T>() instead.")>]
static member Create : unit -> MessagePackSerializer<'T> 

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Target type.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer</a>(*T*)<br />New <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> instance to serialize/deserialize the object tree which the top is *T*.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer">MessagePackSerializer Class</a><br /><a href="Overload_MsgPack_Serialization_MessagePackSerializer_Create">Create Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />