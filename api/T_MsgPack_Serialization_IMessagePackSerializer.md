# IMessagePackSerializer Interface
 

Defines non-generic message pack serializer interface.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public interface IMessagePackSerializer
```

**VB**<br />
``` VB
Public Interface IMessagePackSerializer
```

**VB Usage**<br />
``` VB Usage
Dim instance As IMessagePackSerializer
```

**C++**<br />
``` C++
public interface class IMessagePackSerializer
```

**F#**<br />
``` F#
type IMessagePackSerializer =  interface end
```

The IMessagePackSerializer type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_IMessagePackSerializer_PackTo">PackTo</a></td><td>
Serialize specified object with specified <a href="T_MsgPack_Packer">Packer</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_IMessagePackSerializer_UnpackFrom">UnpackFrom</a></td><td>
Deserialize object with specified <a href="T_MsgPack_Unpacker">Unpacker</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_IMessagePackSerializer_UnpackTo">UnpackTo</a></td><td>
Deserialize collection items with specified <a href="T_MsgPack_Unpacker">Unpacker</a> and stores them to *collection*.</td></tr></table>&nbsp;
<a href="#imessagepackserializer-interface">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializerExtensions_Pack">Pack(Stream, Object)</a></td><td>Overloaded.  
Serializes specified object to the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> with default <a href="T_MsgPack_PackerCompatibilityOptions">PackerCompatibilityOptions</a>.
 (Defined by <a href="T_MsgPack_Serialization_MessagePackSerializerExtensions">MessagePackSerializerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializerExtensions_Pack_1">Pack(Stream, Object, PackerCompatibilityOptions)</a></td><td>Overloaded.  
Serializes specified object to the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.
 (Defined by <a href="T_MsgPack_Serialization_MessagePackSerializerExtensions">MessagePackSerializerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializerExtensions_Unpack">Unpack</a></td><td>
Deserialize object from the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.
 (Defined by <a href="T_MsgPack_Serialization_MessagePackSerializerExtensions">MessagePackSerializerExtensions</a>.)</td></tr></table>&nbsp;
<a href="#imessagepackserializer-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />