# UnpackHelpers.UnpackUInt64Value Method 
 

Invokes <a href="M_MsgPack_Unpacker_ReadNullableUInt64">ReadNullableUInt64(Nullable(UInt64))</a> and returns its result.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[CLSCompliantAttribute(false)]
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
public static ulong UnpackUInt64Value(
	Unpacker unpacker,
	Type objectType,
	string memberName
)
```

**VB**<br />
``` VB
<CLSCompliantAttribute(false)>
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
Public Shared Function UnpackUInt64Value ( 
	unpacker As Unpacker,
	objectType As Type,
	memberName As String
) As ULong
```

**VB Usage**<br />
``` VB Usage
Dim unpacker As Unpacker
Dim objectType As Type
Dim memberName As String
Dim returnValue As ULong

returnValue = UnpackHelpers.UnpackUInt64Value(unpacker, 
	objectType, memberName)
```

**C++**<br />
``` C++
public:
[CLSCompliantAttribute(false)]
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
static unsigned long long UnpackUInt64Value(
	Unpacker^ unpacker, 
	Type^ objectType, 
	String^ memberName
)
```

**F#**<br />
``` F#
[<CLSCompliantAttribute(false)>]
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
static member UnpackUInt64Value : 
        unpacker : Unpacker * 
        objectType : Type * 
        memberName : string -> uint64 

```


#### Parameters
&nbsp;<dl><dt>unpacker</dt><dd>Type: <a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br />The unpacker to be used.</dd><dt>objectType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />The type of the object which is deserializing now.</dd><dt>memberName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">System.String</a><br />The name of the member which is deserializing now.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_self">UInt64</a><br />The unpacked value.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Failed to unpack UInt64 type value from underlying stream.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_UnpackHelpers">UnpackHelpers Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />