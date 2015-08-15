# UnpackHelpers.UnpackCollectionTo(*T*) Method (Unpacker, MessagePackSerializer(*T*), IEnumerable(*T*), Action(*T*))
 

**Note: This API is now obsolete.**

Unpacks the dictionary with the specified method as colletion of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")]
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
public static void UnpackCollectionTo<T>(
	Unpacker unpacker,
	MessagePackSerializer<T> serializer,
	IEnumerable<T> collection,
	Action<T> addition
)

```

**VB**<br />
``` VB
<ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")>
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
Public Shared Sub UnpackCollectionTo(Of T) ( 
	unpacker As Unpacker,
	serializer As MessagePackSerializer(Of T),
	collection As IEnumerable(Of T),
	addition As Action(Of T)
)
```

**VB Usage**<br />
``` VB Usage
Dim unpacker As Unpacker
Dim serializer As MessagePackSerializer(Of T)
Dim collection As IEnumerable(Of T)
Dim addition As Action(Of T)

UnpackHelpers.UnpackCollectionTo(unpacker, 
	serializer, collection, addition)
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"This API is not used at generated serializers in current release, so this API will be removed future.")]
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
generic<typename T>
static void UnpackCollectionTo(
	Unpacker^ unpacker, 
	MessagePackSerializer<T>^ serializer, 
	IEnumerable<T>^ collection, 
	Action<T>^ addition
)
```

**F#**<br />
``` F#
[<ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")>]
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
static member UnpackCollectionTo : 
        unpacker : Unpacker * 
        serializer : MessagePackSerializer<'T> * 
        collection : IEnumerable<'T> * 
        addition : Action<'T> -> unit 

```


#### Parameters
&nbsp;<dl><dt>unpacker</dt><dd>Type: <a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br />The unpacker to unpack the underlying stream.</dd><dt>serializer</dt><dd>Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MsgPack.Serialization.MessagePackSerializer</a>(*T*)<br />The serializer to deserialize elements.</dd><dt>collection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_self">System.Collections.Generic.IEnumerable</a>(*T*)<br />The generic collection instance to be added unpacked elements.</dd><dt>addition</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_self">System.Action</a>(*T*)<br />The delegate which contains the instance method of the *collection*. The parameter is unpacked object.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of elements.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Failed to deserialization.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_UnpackHelpers">UnpackHelpers Class</a><br /><a href="Overload_MsgPack_Serialization_UnpackHelpers_UnpackCollectionTo">UnpackCollectionTo Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />