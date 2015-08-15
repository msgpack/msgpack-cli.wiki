# UnpackHelpers.InvokeUnpackFrom(*T*) Method 
 

**Note: This API is now obsolete.**

Invokes <a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackFromCore">UnpackFromCore(Unpacker)</a> FAMANDASM method directly.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
[ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")]
public static T InvokeUnpackFrom<T>(
	MessagePackSerializer<T> serializer,
	Unpacker unpacker
)

```

**VB**<br />
``` VB
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
<ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")>
Public Shared Function InvokeUnpackFrom(Of T) ( 
	serializer As MessagePackSerializer(Of T),
	unpacker As Unpacker
) As T
```

**VB Usage**<br />
``` VB Usage
Dim serializer As MessagePackSerializer(Of T)
Dim unpacker As Unpacker
Dim returnValue As T

returnValue = UnpackHelpers.InvokeUnpackFrom(serializer, 
	unpacker)
```

**C++**<br />
``` C++
public:
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
[ObsoleteAttribute(L"This API is not used at generated serializers in current release, so this API will be removed future.")]
generic<typename T>
static T InvokeUnpackFrom(
	MessagePackSerializer<T>^ serializer, 
	Unpacker^ unpacker
)
```

**F#**<br />
``` F#
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
[<ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")>]
static member InvokeUnpackFrom : 
        serializer : MessagePackSerializer<'T> * 
        unpacker : Unpacker -> 'T 

```


#### Parameters
&nbsp;<dl><dt>serializer</dt><dd>Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MsgPack.Serialization.MessagePackSerializer</a>(*T*)<br />The invocation target <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.</dd><dt>unpacker</dt><dd>Type: <a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br />The unpacker to be passed to the method.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of deserializing object.</dd></dl>

#### Return Value
Type: *T*<br />A deserialized value.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_UnpackHelpers">UnpackHelpers Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />