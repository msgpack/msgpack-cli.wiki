# UnpackHelpers.UnpackArrayTo(*T*) Method 
 

**Note: This API is now obsolete.**

Unpacks the array to the specified array.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")]
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
public static void UnpackArrayTo<T>(
	Unpacker unpacker,
	MessagePackSerializer<T> serializer,
	T[] array
)

```

**VB**<br />
``` VB
<ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")>
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
Public Shared Sub UnpackArrayTo(Of T) ( 
	unpacker As Unpacker,
	serializer As MessagePackSerializer(Of T),
	array As T()
)
```

**VB Usage**<br />
``` VB Usage
Dim unpacker As Unpacker
Dim serializer As MessagePackSerializer(Of T)
Dim array As T()

UnpackHelpers.UnpackArrayTo(unpacker, serializer, 
	array)
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"This API is not used at generated serializers in current release, so this API will be removed future.")]
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
generic<typename T>
static void UnpackArrayTo(
	Unpacker^ unpacker, 
	MessagePackSerializer<T>^ serializer, 
	array<T>^ array
)
```

**F#**<br />
``` F#
[<ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")>]
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
static member UnpackArrayTo : 
        unpacker : Unpacker * 
        serializer : MessagePackSerializer<'T> * 
        array : 'T[] -> unit 

```


#### Parameters
&nbsp;<dl><dt>unpacker</dt><dd>Type: <a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br />The unpacker to unpack the underlying stream.</dd><dt>serializer</dt><dd>Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MsgPack.Serialization.MessagePackSerializer</a>(*T*)<br />The serializer to deserialize array.</dd><dt>array</dt><dd>Type: *T*[]<br />The array instance to be filled.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the array element.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Failed to deserialization.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_UnpackHelpers">UnpackHelpers Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />