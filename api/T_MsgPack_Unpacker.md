# Unpacker Class
 

Implements deserializing feature of MsgPack.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;MsgPack.Unpacker<br />
**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public abstract class Unpacker : IEnumerable<MessagePackObject>, 
	IEnumerable, IDisposable
```

**VB**<br />
``` VB
Public MustInherit Class Unpacker
	Implements IEnumerable(Of MessagePackObject), IEnumerable, 
	IDisposable
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
```

**C++**<br />
``` C++
public ref class Unpacker abstract : IEnumerable<MessagePackObject>, 
	IEnumerable, IDisposable
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type Unpacker =  
    class
        interface IEnumerable<MessagePackObject>
        interface IEnumerable
        interface IDisposable
    end
```

The Unpacker type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Unpacker__ctor">Unpacker</a></td><td>
Initializes a new instance of the Unpacker class.</td></tr></table>&nbsp;
<a href="#unpacker-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Unpacker_Data">Data</a></td><td> **Obsolete. **
Gets a last unpacked data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Unpacker_IsArrayHeader">IsArrayHeader</a></td><td>
Gets a value indicating whether this instance is positioned to array header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Unpacker_IsCollectionHeader">IsCollectionHeader</a></td><td>
Gets a value indicating whether this instance is positioned to array or map header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Unpacker_IsMapHeader">IsMapHeader</a></td><td>
Gets a value indicating whether this instance is positioned to map header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Unpacker_ItemsCount">ItemsCount</a></td><td>
Gets the items count for current array or map.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Unpacker_LastReadData">LastReadData</a></td><td>
Gets a last unpacked data.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MsgPack_Unpacker_UnderlyingStream">UnderlyingStream</a></td><td>
Gets the underlying stream to handle direct API.</td></tr></table>&nbsp;
<a href="#unpacker-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Unpacker_Create">Create(Stream)</a></td><td>
Creates the new Unpacker from specified stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Unpacker_Create_1">Create(Stream, Boolean)</a></td><td>
Creates the new Unpacker from specified stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_Dispose">Dispose()</a></td><td>
Releases all managed resources.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Unpacker_Dispose_1">Dispose(Boolean)</a></td><td>
Releases unmanaged and optionally managed resources.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Unpacker_EndReadSubtree">EndReadSubtree</a></td><td>
Ends the read subtree.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_GetEnumerator">GetEnumerator</a></td><td>
Gets <a href="http://msdn2.microsoft.com/en-us/library/78dfe2yb" target="_self">IEnumerator(T)</a> to enumerate <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> from source stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_Read">Read</a></td><td>
Reads next Message Pack entry.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadArrayLength">ReadArrayLength</a></td><td>
Reads next array length value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadBinary">ReadBinary</a></td><td>
Reads next byte array value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadBoolean">ReadBoolean</a></td><td>
Reads next <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadByte">ReadByte</a></td><td>
Reads next <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> value from current stream.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Unpacker_ReadCore">ReadCore</a></td><td>
Reads next Message Pack entry.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadDouble">ReadDouble</a></td><td>
Reads next <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_self">Double</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadInt16">ReadInt16</a></td><td>
Reads next <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_self">Int16</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadInt32">ReadInt32</a></td><td>
Reads next <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadInt64">ReadInt64</a></td><td>
Reads next <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadItem">ReadItem</a></td><td>
Gets a current item or collection as single <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> from the stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadItemData">ReadItemData</a></td><td>
Gets a current item or collection as single <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> from the stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadMapLength">ReadMapLength</a></td><td>
Reads next map length value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadMessagePackExtendedTypeObject">ReadMessagePackExtendedTypeObject</a></td><td>
Reads next <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadNullableBoolean">ReadNullableBoolean</a></td><td>
Reads next nullable <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadNullableByte">ReadNullableByte</a></td><td>
Reads next nullable <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadNullableDouble">ReadNullableDouble</a></td><td>
Reads next nullable <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_self">Double</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadNullableInt16">ReadNullableInt16</a></td><td>
Reads next nullable <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_self">Int16</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadNullableInt32">ReadNullableInt32</a></td><td>
Reads next nullable <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadNullableInt64">ReadNullableInt64</a></td><td>
Reads next nullable <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadNullableMessagePackExtendedTypeObject">ReadNullableMessagePackExtendedTypeObject</a></td><td>
Reads next nullable <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadNullableSByte">ReadNullableSByte</a></td><td>
Reads next nullable <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">SByte</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadNullableSingle">ReadNullableSingle</a></td><td>
Reads next nullable <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_self">Single</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadNullableUInt16">ReadNullableUInt16</a></td><td>
Reads next nullable <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_self">UInt16</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadNullableUInt32">ReadNullableUInt32</a></td><td>
Reads next nullable <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_self">UInt32</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadNullableUInt64">ReadNullableUInt64</a></td><td>
Reads next nullable <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_self">UInt64</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadObject">ReadObject</a></td><td>
Reads next value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadSByte">ReadSByte</a></td><td>
Reads next <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">SByte</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadSingle">ReadSingle</a></td><td>
Reads next <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_self">Single</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadString">ReadString</a></td><td>
Reads next utf-8 encoded string value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadSubtree">ReadSubtree</a></td><td>
Starts unpacking of current subtree.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Unpacker_ReadSubtreeCore">ReadSubtreeCore</a></td><td>
Starts unpacking of current subtree.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadUInt16">ReadUInt16</a></td><td>
Reads next <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_self">UInt16</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadUInt32">ReadUInt32</a></td><td>
Reads next <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_self">UInt32</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_ReadUInt64">ReadUInt64</a></td><td>
Reads next <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_self">UInt64</a> value from current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_Skip">Skip</a></td><td>
Skips the subtree where the root is the current entry, and returns skipped byte length.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Unpacker_SkipCore">SkipCore</a></td><td>
Skips the subtree where the root is the current entry, and returns skipped byte length.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_UnpackSubtree">UnpackSubtree</a></td><td>
Unpacks current subtree and returns subtree root as array or map.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Unpacker_UnpackSubtreeData">UnpackSubtreeData</a></td><td>
Unpacks current subtree and returns subtree root as array or map.</td></tr></table>&nbsp;
<a href="#unpacker-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_PackerUnpackerExtensions_Unpack__1">Unpack(T)()</a></td><td>Overloaded.  
Unpacks specified type value with the default context.
 (Defined by <a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_PackerUnpackerExtensions_Unpack__1_1">Unpack(T)(SerializationContext)</a></td><td>Overloaded.  
Unpacks specified type value with the specified context.
 (Defined by <a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions</a>.)</td></tr></table>&nbsp;
<a href="#unpacker-class">Back to Top</a>

## Remarks
Unpacker implements three mode, that is 'Streaming', 'Enumerating', 'Skipping', and 'Subtree'.
&nbsp;<ul><li><strong>Streaming</strong>

When the <a href="M_MsgPack_Unpacker_Read">Read()</a> is called, unpacker go into 'Streaming' mode. In this mode, unpacker unpacks individual entries as <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> via <a href="P_MsgPack_Unpacker_Data">Data</a> property. If the underlying stream is ended unexpectedly, then <a href="M_MsgPack_Unpacker_Read">Read()</a> returns `false`, and <a href="P_MsgPack_Unpacker_Data">Data</a> will be `null`. Note that if the underlying stream is feeded, that is the Length is expanded and its Position is not forwarded, subsequent <a href="M_MsgPack_Unpacker_Read">Read()</a> invocation will success, and <a href="P_MsgPack_Unpacker_Data">Data</a> is set as complete entry which reflects feeded binary.

If the reading of the entry is completed, that is the <a href="P_MsgPack_Unpacker_Data">Data</a> is not `null`, unpacker can transit other mode.</li><li><strong>Enumerating</strong>

When the <a href="M_MsgPack_Unpacker_GetEnumerator">GetEnumerator()</a> is called and the enumeration is started, unpacker go into 'Enumerating' mode. In this mode, unpacker unpacks individual entries as <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> via Current property. If the underlying stream is ended unexpectedly, enumeration is interrupted. The interrupted unpacker cannot be resume.

Once the enumeration is completed gracefully, unpacker can transit other mode.</li><li><strong>Skipping</strong>

When the <a href="M_MsgPack_Unpacker_Skip">Skip()</a> is called, unpacker go into 'Skipping' mode. In this mode, unpacker scans the subtree where the root is current item, then returns skipped byte length. If the underlying stream is ended unexpectedly, it returns `null`. Note that if the underlying stream is feeded, that is the Length is expanded and its Position is not forwarded, subsequent <a href="M_MsgPack_Unpacker_Skip">Skip()</a> invocation will success, and returns length as complete entry which reflects feeded binary.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>If the underlying <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> is cannot be seeked (that is, CanSeek is `false`), DO NOT use this method. You can buffering the content via <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_self">MemoryStream</a> instead, for example.</td></tr></table>&nbsp;
If the skipping of the subtree is completed, that is the return value is not `null`, unpacker can transit other mode.</li><li><strong>Subtree</strong>

When the <a href="M_MsgPack_Unpacker_ReadSubtree">ReadSubtree()</a> is called, unpacker go into 'Subtree' mode. In this mode, any operation for this unpacker instance is invalid. Instead of use this instance itself, you can use subtree unpacker returned from <a href="M_MsgPack_Unpacker_ReadSubtree">ReadSubtree()</a>. The subtree unpacker is the instance which scope is limited to the subtree where the root is the current entry when <a href="M_MsgPack_Unpacker_ReadSubtree">ReadSubtree()</a> is called. The subtree unpacker also have its own mode and state.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td><a href="M_MsgPack_Unpacker_Dispose">Dispose()</a> of the subtree unpacker must be called to indicate subtree unpacking is gracefully completed. When the extra entries are remained in the subtree, these will be skipped on the disposal process.</td></tr></table>&nbsp;
Once the subtree unpacking is completed gracefully, that is, <a href="M_MsgPack_Unpacker_Dispose">Dispose()</a> on the subtree unpacker called, the parant unpacker can transit other mode.</li></ul>

## See Also


#### Reference
<a href="N_MsgPack">MsgPack Namespace</a><br /><a href="T_MsgPack_Unpacking">MsgPack.Unpacking</a><br />