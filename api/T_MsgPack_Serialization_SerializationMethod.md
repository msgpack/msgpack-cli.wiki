# SerializationMethod Enumeration
 

Represents serialization method for complex types.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public enum SerializationMethod
```

**VB**<br />
``` VB
Public Enumeration SerializationMethod
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializationMethod
```

**C++**<br />
``` C++
public enum class SerializationMethod
```

**F#**<br />
``` F#
type SerializationMethod
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MsgPack.Serialization.SerializationMethod.Array">**Array**</td><td>0</td><td>The object will be serialized as array which is ordered by member ID. This is default and more interoperable option.</td></tr><tr><td /><td target="F:MsgPack.Serialization.SerializationMethod.Map">**Map**</td><td>1</td><td>The object will be serialized as map which is ordered by member ID. This is a bit slower than array, but more stable for forward/backward compatibility.</td></tr></table>

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />