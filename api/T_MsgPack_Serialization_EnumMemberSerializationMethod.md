# EnumMemberSerializationMethod Enumeration
 

Represents individual enum typed member serialization method.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public enum EnumMemberSerializationMethod
```

**VB**<br />
``` VB
Public Enumeration EnumMemberSerializationMethod
```

**VB Usage**<br />
``` VB Usage
Dim instance As EnumMemberSerializationMethod
```

**C++**<br />
``` C++
public enum class EnumMemberSerializationMethod
```

**F#**<br />
``` F#
type EnumMemberSerializationMethod
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MsgPack.Serialization.EnumMemberSerializationMethod.Default">**Default**</td><td>0</td><td>Respects setting in enum type itself or system default.</td></tr><tr><td /><td target="F:MsgPack.Serialization.EnumMemberSerializationMethod.ByName">**ByName**</td><td>1</td><td>Enums are serialized with their name. It is more torelant to versioning but less efficient.</td></tr><tr><td /><td target="F:MsgPack.Serialization.EnumMemberSerializationMethod.ByUnderlyingValue">**ByUnderlyingValue**</td><td>2</td><td>Enums are serialized with their underlying value. It is more efficient but less torelant to versioning.</td></tr></table>

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />