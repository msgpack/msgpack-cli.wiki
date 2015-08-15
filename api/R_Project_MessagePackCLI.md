# Namespaces
 

MessagePack for CLI is interoperable serialization library for any CLI environments (C#, VB, F#, etc. on CLR(.NET), Mono, etc.). Site: http://cli.msgpack.org/


## Namespaces
&nbsp;<table><tr><th>Namespace</th><th>Description</th></tr><tr><td><a href="N_MsgPack">MsgPack</a></td><td>

`MsgPack` namespace defines primitives of MessagePack for CLI.

It includes <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> which is lightweight object representing MessagePack type system, <a href="T_MsgPack_Packer">Packer</a> which is packing primitive, and <a href="T_MsgPack_Unpacker">Unpacker</a> which is unpacking primitive.

Although you should usually use convinience <a href="N_MsgPack_Serialization">MsgPack.Serialization</a> APIs to serialize or deserialize object in MessagePack format, you can use these primitives to control over serialization depending on internal state of the target object, etc.</td></tr><tr><td><a href="G_MsgPack_Serialization">MsgPack.Serialization</a></td><td></td></tr></table>&nbsp;
