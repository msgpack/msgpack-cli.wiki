# UnpackHelpers.UnpackCollectionTo(*TDiscarded*) Method (Unpacker, IEnumerable, Func(Object, *TDiscarded*))
 

**Note: This API is now obsolete.**

Unpacks the collection with the specified method as colletion of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")]
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
public static void UnpackCollectionTo<TDiscarded>(
	Unpacker unpacker,
	IEnumerable collection,
	Func<Object, TDiscarded> addition
)

```

**VB**<br />
``` VB
<ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")>
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
Public Shared Sub UnpackCollectionTo(Of TDiscarded) ( 
	unpacker As Unpacker,
	collection As IEnumerable,
	addition As Func(Of Object, TDiscarded)
)
```

**VB Usage**<br />
``` VB Usage
Dim unpacker As Unpacker
Dim collection As IEnumerable
Dim addition As Func(Of Object, TDiscarded)

UnpackHelpers.UnpackCollectionTo(unpacker, 
	collection, addition)
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"This API is not used at generated serializers in current release, so this API will be removed future.")]
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
generic<typename TDiscarded>
static void UnpackCollectionTo(
	Unpacker^ unpacker, 
	IEnumerable^ collection, 
	Func<Object^, TDiscarded>^ addition
)
```

**F#**<br />
``` F#
[<ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")>]
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
static member UnpackCollectionTo : 
        unpacker : Unpacker * 
        collection : IEnumerable * 
        addition : Func<Object, 'TDiscarded> -> unit 

```


#### Parameters
&nbsp;<dl><dt>unpacker</dt><dd>Type: <a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br />The unpacker to unpack the underlying stream.</dd><dt>collection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_self">System.Collections.IEnumerable</a><br />The non-generic collection instance to be added unpacked elements.</dd><dt>addition</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_self">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">Object</a>, *TDiscarded*)<br />The delegate which contains the instance method of the *collection*. The parameter is unpacked object.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TDiscarded</dt><dd>The return type of Add method.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Failed to deserialization.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_UnpackHelpers">UnpackHelpers Class</a><br /><a href="Overload_MsgPack_Serialization_UnpackHelpers_UnpackCollectionTo">UnpackCollectionTo Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />