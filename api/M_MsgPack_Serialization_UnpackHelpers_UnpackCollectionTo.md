# UnpackHelpers.UnpackCollectionTo Method (Unpacker, IEnumerable, Action(Object))
 

**Note: This API is now obsolete.**

Unpacks the collection with the specified method as colletion of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
[ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")]
public static void UnpackCollectionTo(
	Unpacker unpacker,
	IEnumerable collection,
	Action<Object> addition
)
```

**VB**<br />
``` VB
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
<ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")>
Public Shared Sub UnpackCollectionTo ( 
	unpacker As Unpacker,
	collection As IEnumerable,
	addition As Action(Of Object)
)
```

**VB Usage**<br />
``` VB Usage
Dim unpacker As Unpacker
Dim collection As IEnumerable
Dim addition As Action(Of Object)

UnpackHelpers.UnpackCollectionTo(unpacker, 
	collection, addition)
```

**C++**<br />
``` C++
public:
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
[ObsoleteAttribute(L"This API is not used at generated serializers in current release, so this API will be removed future.")]
static void UnpackCollectionTo(
	Unpacker^ unpacker, 
	IEnumerable^ collection, 
	Action<Object^>^ addition
)
```

**F#**<br />
``` F#
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
[<ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")>]
static member UnpackCollectionTo : 
        unpacker : Unpacker * 
        collection : IEnumerable * 
        addition : Action<Object> -> unit 

```


#### Parameters
&nbsp;<dl><dt>unpacker</dt><dd>Type: <a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br />The unpacker to unpack the underlying stream.</dd><dt>collection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_self">System.Collections.IEnumerable</a><br />The non-generic collection instance to be added unpacked elements.</dd><dt>addition</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_self">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">Object</a>)<br />The delegate which contains the instance method of the *collection*. The parameter is unpacked object.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Failed to deserialization.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_UnpackHelpers">UnpackHelpers Class</a><br /><a href="Overload_MsgPack_Serialization_UnpackHelpers_UnpackCollectionTo">UnpackCollectionTo Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />