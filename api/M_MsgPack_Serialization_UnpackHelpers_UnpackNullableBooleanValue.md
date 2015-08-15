# UnpackHelpers.UnpackNullableBooleanValue Method 
 

Invokes <a href="M_MsgPack_Unpacker_ReadNullableBoolean">ReadNullableBoolean(Nullable(Boolean))</a> and returns its result.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
public static Nullable<bool> UnpackNullableBooleanValue(
	Unpacker unpacker,
	Type objectType,
	string memberName
)
```

**VB**<br />
``` VB
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
Public Shared Function UnpackNullableBooleanValue ( 
	unpacker As Unpacker,
	objectType As Type,
	memberName As String
) As Nullable(Of Boolean)
```

**VB Usage**<br />
``` VB Usage
Dim unpacker As Unpacker
Dim objectType As Type
Dim memberName As String
Dim returnValue As Nullable(Of Boolean)

returnValue = UnpackHelpers.UnpackNullableBooleanValue(unpacker, 
	objectType, memberName)
```

**C++**<br />
``` C++
public:
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
static Nullable<bool> UnpackNullableBooleanValue(
	Unpacker^ unpacker, 
	Type^ objectType, 
	String^ memberName
)
```

**F#**<br />
``` F#
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
static member UnpackNullableBooleanValue : 
        unpacker : Unpacker * 
        objectType : Type * 
        memberName : string -> Nullable<bool> 

```


#### Parameters
&nbsp;<dl><dt>unpacker</dt><dd>Type: <a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br />The unpacker to be used.</dd><dt>objectType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />The type of the object which is deserializing now.</dd><dt>memberName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">System.String</a><br />The name of the member which is deserializing now.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_self">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a>)<br />The unpacked value.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Failed to unpack Boolean type value from underlying stream.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_UnpackHelpers">UnpackHelpers Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />