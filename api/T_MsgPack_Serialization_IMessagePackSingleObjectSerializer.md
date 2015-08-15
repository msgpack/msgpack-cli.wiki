# IMessagePackSingleObjectSerializer Interface
 

Defines non-generic message pack serializer interface for byte array which contains a single object.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public interface IMessagePackSingleObjectSerializer : IMessagePackSerializer
```

**VB**<br />
``` VB
Public Interface IMessagePackSingleObjectSerializer
	Inherits IMessagePackSerializer
```

**VB Usage**<br />
``` VB Usage
Dim instance As IMessagePackSingleObjectSerializer
```

**C++**<br />
``` C++
public interface class IMessagePackSingleObjectSerializer : IMessagePackSerializer
```

**F#**<br />
``` F#
type IMessagePackSingleObjectSerializer =  
    interface
        interface IMessagePackSerializer
    end
```

The IMessagePackSingleObjectSerializer type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_IMessagePackSingleObjectSerializer_PackSingleObject">PackSingleObject</a></td><td>
Serialize specified object to the array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_IMessagePackSerializer_PackTo">PackTo</a></td><td>
Serialize specified object with specified <a href="T_MsgPack_Packer">Packer</a>.
 (Inherited from <a href="T_MsgPack_Serialization_IMessagePackSerializer">IMessagePackSerializer</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_IMessagePackSerializer_UnpackFrom">UnpackFrom</a></td><td>
Deserialize object with specified <a href="T_MsgPack_Unpacker">Unpacker</a>.
 (Inherited from <a href="T_MsgPack_Serialization_IMessagePackSerializer">IMessagePackSerializer</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_IMessagePackSingleObjectSerializer_UnpackSingleObject">UnpackSingleObject</a></td><td>
Deserialize a single object from the array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> which contains a serialized object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_IMessagePackSerializer_UnpackTo">UnpackTo</a></td><td>
Deserialize collection items with specified <a href="T_MsgPack_Unpacker">Unpacker</a> and stores them to *collection*.
 (Inherited from <a href="T_MsgPack_Serialization_IMessagePackSerializer">IMessagePackSerializer</a>.)</td></tr></table>&nbsp;
<a href="#imessagepacksingleobjectserializer-interface">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializerExtensions_Pack">Pack(Stream, Object)</a></td><td>Overloaded.  
Serializes specified object to the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> with default <a href="T_MsgPack_PackerCompatibilityOptions">PackerCompatibilityOptions</a>.
 (Defined by <a href="T_MsgPack_Serialization_MessagePackSerializerExtensions">MessagePackSerializerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializerExtensions_Pack_1">Pack(Stream, Object, PackerCompatibilityOptions)</a></td><td>Overloaded.  
Serializes specified object to the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.
 (Defined by <a href="T_MsgPack_Serialization_MessagePackSerializerExtensions">MessagePackSerializerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializerExtensions_Unpack">Unpack</a></td><td>
Deserialize object from the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.
 (Defined by <a href="T_MsgPack_Serialization_MessagePackSerializerExtensions">MessagePackSerializerExtensions</a>.)</td></tr></table>&nbsp;
<a href="#imessagepacksingleobjectserializer-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />