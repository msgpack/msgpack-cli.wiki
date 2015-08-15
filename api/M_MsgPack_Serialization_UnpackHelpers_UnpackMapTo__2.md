# UnpackHelpers.UnpackMapTo(*TKey*, *TValue*) Method (Unpacker, MessagePackSerializer(*TKey*), MessagePackSerializer(*TValue*), IDictionary(*TKey*, *TValue*))
 

**Note: This API is now obsolete.**

Unpacks the dictionary with the specified method as colletion of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")]
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
public static void UnpackMapTo<TKey, TValue>(
	Unpacker unpacker,
	MessagePackSerializer<TKey> keySerializer,
	MessagePackSerializer<TValue> valueSerializer,
	IDictionary<TKey, TValue> dictionary
)

```

**VB**<br />
``` VB
<ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")>
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
Public Shared Sub UnpackMapTo(Of TKey, TValue) ( 
	unpacker As Unpacker,
	keySerializer As MessagePackSerializer(Of TKey),
	valueSerializer As MessagePackSerializer(Of TValue),
	dictionary As IDictionary(Of TKey, TValue)
)
```

**VB Usage**<br />
``` VB Usage
Dim unpacker As Unpacker
Dim keySerializer As MessagePackSerializer(Of TKey)
Dim valueSerializer As MessagePackSerializer(Of TValue)
Dim dictionary As IDictionary(Of TKey, TValue)

UnpackHelpers.UnpackMapTo(unpacker, keySerializer, 
	valueSerializer, dictionary)
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"This API is not used at generated serializers in current release, so this API will be removed future.")]
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
generic<typename TKey, typename TValue>
static void UnpackMapTo(
	Unpacker^ unpacker, 
	MessagePackSerializer<TKey>^ keySerializer, 
	MessagePackSerializer<TValue>^ valueSerializer, 
	IDictionary<TKey, TValue>^ dictionary
)
```

**F#**<br />
``` F#
[<ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")>]
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
static member UnpackMapTo : 
        unpacker : Unpacker * 
        keySerializer : MessagePackSerializer<'TKey> * 
        valueSerializer : MessagePackSerializer<'TValue> * 
        dictionary : IDictionary<'TKey, 'TValue> -> unit 

```


#### Parameters
&nbsp;<dl><dt>unpacker</dt><dd>Type: <a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br />The unpacker to unpack the underlying stream.</dd><dt>keySerializer</dt><dd>Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MsgPack.Serialization.MessagePackSerializer</a>(*TKey*)<br />The serializer to deserialize key elements.</dd><dt>valueSerializer</dt><dd>Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MsgPack.Serialization.MessagePackSerializer</a>(*TValue*)<br />The serializer to deserialize value elements.</dd><dt>dictionary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_self">System.Collections.Generic.IDictionary</a>(*TKey*, *TValue*)<br />The generic dictionary instance to be added unpacked elements.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>The type of keys.</dd><dt>TValue</dt><dd>The type of values.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Failed to deserialization.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_UnpackHelpers">UnpackHelpers Class</a><br /><a href="Overload_MsgPack_Serialization_UnpackHelpers_UnpackMapTo">UnpackMapTo Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />