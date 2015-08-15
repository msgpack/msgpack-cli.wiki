# SerializationMethodGeneratorOption Enumeration
 

Define options of serializer generation.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public enum SerializationMethodGeneratorOption
```

**VB**<br />
``` VB
Public Enumeration SerializationMethodGeneratorOption
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializationMethodGeneratorOption
```

**C++**<br />
``` C++
public enum class SerializationMethodGeneratorOption
```

**F#**<br />
``` F#
type SerializationMethodGeneratorOption
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MsgPack.Serialization.SerializationMethodGeneratorOption.CanDump">**CanDump**</td><td>0</td><td>The generated method IL can be dumped to the current directory. It is intended for the runtime, you cannot use this option.</td></tr><tr><td /><td target="F:MsgPack.Serialization.SerializationMethodGeneratorOption.CanCollect">**CanCollect**</td><td>1</td><td>The entire generated method can be collected by GC when it is no longer used.</td></tr><tr><td /><td target="F:MsgPack.Serialization.SerializationMethodGeneratorOption.Fast">**Fast**</td><td>2</td><td>Prefer performance. This options is default.</td></tr></table>

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />