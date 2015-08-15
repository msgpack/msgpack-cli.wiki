# UnpackHelpers.UnpackMapTo Method (Unpacker, IDictionary)
 

**Note: This API is now obsolete.**

Unpacks the dictionary with the specified method as colletion of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
[ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")]
public static void UnpackMapTo(
	Unpacker unpacker,
	IDictionary dictionary
)
```

**VB**<br />
``` VB
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
<ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")>
Public Shared Sub UnpackMapTo ( 
	unpacker As Unpacker,
	dictionary As IDictionary
)
```

**VB Usage**<br />
``` VB Usage
Dim unpacker As Unpacker
Dim dictionary As IDictionaryUnpackHelpers.UnpackMapTo(unpacker, dictionary)
```

**C++**<br />
``` C++
public:
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
[ObsoleteAttribute(L"This API is not used at generated serializers in current release, so this API will be removed future.")]
static void UnpackMapTo(
	Unpacker^ unpacker, 
	IDictionary^ dictionary
)
```

**F#**<br />
``` F#
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
[<ObsoleteAttribute("This API is not used at generated serializers in current release, so this API will be removed future.")>]
static member UnpackMapTo : 
        unpacker : Unpacker * 
        dictionary : IDictionary -> unit 

```


#### Parameters
&nbsp;<dl><dt>unpacker</dt><dd>Type: <a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br />The unpacker to unpack the underlying stream.</dd><dt>dictionary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9dhwsays" target="_self">System.Collections.IDictionary</a><br />The non-generic dictionary instance to be added unpacked elements.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Failed to deserialization.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_UnpackHelpers">UnpackHelpers Class</a><br /><a href="Overload_MsgPack_Serialization_UnpackHelpers_UnpackMapTo">UnpackMapTo Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />