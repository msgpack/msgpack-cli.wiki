# MsgPack Namespace
 


`MsgPack` namespace defines primitives of MessagePack for CLI.

It includes <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> which is lightweight object representing MessagePack type system, <a href="T_MsgPack_Packer">Packer</a> which is packing primitive, and <a href="T_MsgPack_Unpacker">Unpacker</a> which is unpacking primitive.

Although you should usually use convinience <a href="N_MsgPack_Serialization">MsgPack.Serialization</a> APIs to serialize or deserialize object in MessagePack format, you can use these primitives to control over serialization depending on internal state of the target object, etc.



## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_InvalidMessagePackStreamException">InvalidMessagePackStreamException</a></td><td>
Exception occured when inbound stream is invalid as serialized Message Pack stream.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_KnownExtTypeCode">KnownExtTypeCode</a></td><td>
Defines known ext type code for MessagePack for CLI.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_KnownExtTypeName">KnownExtTypeName</a></td><td>
Defines known ext type name for MessagePack for CLI.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_MessageNotSupportedException">MessageNotSupportedException</a></td><td>
Exception occurs when serialized stream contains structures or features which will never be supported by MsgPack/CLI implementation.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_MessagePackConvert">MessagePackConvert</a></td><td>
Define common convert rountines specific to MessagePack.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a></td><td>
Implements <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_self">IDictionary(TKey, TValue)</a> for <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_MessagePackObjectDictionary_KeySet">MessagePackObjectDictionary.KeySet</a></td><td>
Represents the set of <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a> keys.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_MessagePackObjectDictionary_ValueCollection">MessagePackObjectDictionary.ValueCollection</a></td><td>
Represents the collection of values in a <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_MessagePackObjectEqualityComparer">MessagePackObjectEqualityComparer</a></td><td>
Implements <a href="http://msdn2.microsoft.com/en-us/library/ms132123" target="_self">EqualityComparer(T)</a> of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>
Represents unpacking error when message type is unknown or unavailable.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_Packer">Packer</a></td><td>
Implements serialization feature of MsgPack.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions</a></td><td>
Defines extension method to pack or unpack various objects.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_PackingOptions">PackingOptions</a></td><td>
Represents options of packing.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_UnassignedMessageTypeException">UnassignedMessageTypeException</a></td><td>
Represents unpacking error when message type is not valid because 0xC1 will never be assigned.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_Unpacker">Unpacker</a></td><td>
Implements deserializing feature of MsgPack.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_UnpackException">UnpackException</a></td><td>
Represents generic unpacking error.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_Unpacking">Unpacking</a></td><td>
Defines direct conversion value from/to Message Pack binary stream without intermediate <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_UnpackingStream">UnpackingStream</a></td><td>
Represents raw binary as read only <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MsgPack_UnpackingStreamReader">UnpackingStreamReader</a></td><td>
Implements <a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_self">TextReader</a> which reads raw binary <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> with specific <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a>.</td></tr></table>

## Structures
&nbsp;<table><tr><th></th><th>Structure</th><th>Description</th></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a></td><td>
Represents Message Pack extended type object.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_MsgPack_MessagePackObject">MessagePackObject</a></td><td>
Represents deserialized object of MsgPack.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_MsgPack_MessagePackObjectDictionary_Enumerator">MessagePackObjectDictionary.Enumerator</a></td><td>
Enumerates the elements of a <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a> in order.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_MsgPack_MessagePackObjectDictionary_KeySet_Enumerator">MessagePackObjectDictionary.KeySet.Enumerator</a></td><td>
Enumerates the elements of a <a href="T_MsgPack_MessagePackObjectDictionary_KeySet">MessagePackObjectDictionary.KeySet</a>.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_MsgPack_MessagePackObjectDictionary_ValueCollection_Enumerator">MessagePackObjectDictionary.ValueCollection.Enumerator</a></td><td>
Enumerates the elements of a <a href="T_MsgPack_MessagePackObjectDictionary_ValueCollection">MessagePackObjectDictionary.ValueCollection</a>.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_MsgPack_UnpackingResult_1">UnpackingResult(T)</a></td><td>
Represents result of direct conversion from the byte array.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_MsgPack_IPackable">IPackable</a></td><td>
Represents objects which knows how to pack ifself using specified <a href="T_MsgPack_Packer">Packer</a>.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_MsgPack_IUnpackable">IUnpackable</a></td><td>
Defines interface for object which can be deserialzed from MessagePack object.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_MsgPack_PackerCompatibilityOptions">PackerCompatibilityOptions</a></td><td>
Defines compatibility options for <a href="T_MsgPack_Packer">Packer</a>.</td></tr></table>&nbsp;
