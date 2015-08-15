# MessagePackSerializer.Create(*T*) Method (SerializationContext)
 

**Note: This API is now obsolete.**

Creates new <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> instance with specified <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use Get<T>(SerializationContext) instead.")]
public static MessagePackSerializer<T> Create<T>(
	SerializationContext context
)

```

**VB**<br />
``` VB
<ObsoleteAttribute("Use Get<T>(SerializationContext) instead.")>
Public Shared Function Create(Of T) ( 
	context As SerializationContext
) As MessagePackSerializer(Of T)
```

**VB Usage**<br />
``` VB Usage
Dim context As SerializationContext
Dim returnValue As MessagePackSerializer(Of T)

returnValue = MessagePackSerializer.Create(context)
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"Use Get<T>(SerializationContext) instead.")]
generic<typename T>
static MessagePackSerializer<T>^ Create(
	SerializationContext^ context
)
```

**F#**<br />
``` F#
[<ObsoleteAttribute("Use Get<T>(SerializationContext) instead.")>]
static member Create : 
        context : SerializationContext -> MessagePackSerializer<'T> 

```


#### Parameters
&nbsp;<dl><dt>context</dt><dd>Type: <a href="T_MsgPack_Serialization_SerializationContext">MsgPack.Serialization.SerializationContext</a><br /><a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> to store known/created serializers.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Target type.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer</a>(*T*)<br />New <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> instance to serialize/deserialize the object tree which the top is *T*.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*context* is `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer">MessagePackSerializer Class</a><br /><a href="Overload_MsgPack_Serialization_MessagePackSerializer_Create">Create Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />