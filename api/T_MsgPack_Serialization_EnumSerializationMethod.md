# EnumSerializationMethod Enumeration
 

Represents enum type serialization method.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public enum EnumSerializationMethod
```

**VB**<br />
``` VB
Public Enumeration EnumSerializationMethod
```

**VB Usage**<br />
``` VB Usage
Dim instance As EnumSerializationMethod
```

**C++**<br />
``` C++
public enum class EnumSerializationMethod
```

**F#**<br />
``` F#
type EnumSerializationMethod
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MsgPack.Serialization.EnumSerializationMethod.ByName">**ByName**</td><td>0</td><td>Enums are serialized with their name. It is more torelant to versioning but less efficient.</td></tr><tr><td /><td target="F:MsgPack.Serialization.EnumSerializationMethod.ByUnderlyingValue">**ByUnderlyingValue**</td><td>1</td><td>Enums are serialized with their underlying value. It is more efficient but less torelant to versioning.</td></tr></table>

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />