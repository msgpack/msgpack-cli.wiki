# UnpackHelpers.UnpackCollectionTo(*T*, *TDiscarded*) Method (Unpacker, MessagePackSerializer(*T*), IEnumerable(*T*), Func(*T*, *TDiscarded*))
 

**Note: This API is now obsolete.**

Unpacks the dictionary with the specified method as colletion of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
[ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")]
public static void UnpackCollectionTo<T, TDiscarded>(
	Unpacker unpacker,
	MessagePackSerializer<T> serializer,
	IEnumerable<T> collection,
	Func<T, TDiscarded> addition
)

```

**VB**<br />
``` VB
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
<ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")>
Public Shared Sub UnpackCollectionTo(Of T, TDiscarded) ( 
	unpacker As Unpacker,
	serializer As MessagePackSerializer(Of T),
	collection As IEnumerable(Of T),
	addition As Func(Of T, TDiscarded)
)
```

**VB Usage**<br />
``` VB Usage
Dim unpacker As Unpacker
Dim serializer As MessagePackSerializer(Of T)
Dim collection As IEnumerable(Of T)
Dim addition As Func(Of T, TDiscarded)

UnpackHelpers.UnpackCollectionTo(unpacker, 
	serializer, collection, addition)
```

**C++**<br />
``` C++
public:
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
[ObsoleteAttribute(L"This API is not used at generated serializers in current release, so this API will be removed future.")]
generic<typename T, typename TDiscarded>
static void UnpackCollectionTo(
	Unpacker^ unpacker, 
	MessagePackSerializer<T>^ serializer, 
	IEnumerable<T>^ collection, 
	Func<T, TDiscarded>^ addition
)
```

**F#**<br />
``` F#
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
[<ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")>]
static member UnpackCollectionTo : 
        unpacker : Unpacker * 
        serializer : MessagePackSerializer<'T> * 
        collection : IEnumerable<'T> * 
        addition : Func<'T, 'TDiscarded> -> unit 

```


#### Parameters
&nbsp;<dl><dt>unpacker</dt><dd>Type: <a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br />The unpacker to unpack the underlying stream.</dd><dt>serializer</dt><dd>Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MsgPack.Serialization.MessagePackSerializer</a>(*T*)<br />The serializer to deserialize elements.</dd><dt>collection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_self">System.Collections.Generic.IEnumerable</a>(*T*)<br />The generic collection instance to be added unpacked elements.</dd><dt>addition</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_self">System.Func</a>(*T*, *TDiscarded*)<br />The delegate which contains the instance method of the *collection*. The parameter is unpacked object.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of elements.</dd><dt>TDiscarded</dt><dd>The return type of Add method.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Failed to deserialization.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_UnpackHelpers">UnpackHelpers Class</a><br /><a href="Overload_MsgPack_Serialization_UnpackHelpers_UnpackCollectionTo">UnpackCollectionTo Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />