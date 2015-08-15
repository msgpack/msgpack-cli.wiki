# Packer Class
 

Implements serialization feature of MsgPack.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;MsgPack.Packer<br />
**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public abstract class Packer : IDisposable
```

**VB**<br />
``` VB
Public MustInherit Class Packer
	Implements IDisposable
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
```

**C++**<br />
``` C++
public ref class Packer abstract : IDisposable
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type Packer =  
    class
        interface IDisposable
    end
```

The Packer type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer__ctor">Packer()</a></td><td>
Initializes a new instance of the Packer class with <a href="P_MsgPack_Packer_DefaultCompatibilityOptions">DefaultCompatibilityOptions</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer__ctor_1">Packer(PackerCompatibilityOptions)</a></td><td>
Initializes a new instance of the Packer class with specified <a href="T_MsgPack_PackerCompatibilityOptions">PackerCompatibilityOptions</a>.</td></tr></table>&nbsp;
<a href="#packer-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Packer_CanSeek">CanSeek</a></td><td>
Get whether this class supports seek operation and quering <a href="P_MsgPack_Packer_Position">Position</a> property.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Packer_CompatibilityOptions">CompatibilityOptions</a></td><td>
Gets a compatibility options for this instance.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_MsgPack_Packer_DefaultCompatibilityOptions">DefaultCompatibilityOptions</a></td><td>
Gets or sets the default <a href="T_MsgPack_PackerCompatibilityOptions">PackerCompatibilityOptions</a> for all instances.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_Packer_Position">Position</a></td><td>
Get current position of underlying stream.</td></tr></table>&nbsp;
<a href="#packer-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Packer_Create">Create(Stream)</a></td><td>
Create standard Safe Packer instancde wrapping specified <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> with <a href="P_MsgPack_Packer_DefaultCompatibilityOptions">DefaultCompatibilityOptions</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Packer_Create_1">Create(Stream, PackerCompatibilityOptions)</a></td><td>
Create standard Safe Packer instancde wrapping specified <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> with specified <a href="T_MsgPack_PackerCompatibilityOptions">PackerCompatibilityOptions</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Packer_Create_3">Create(Stream, Boolean)</a></td><td>
Create standard Safe Packer instancde wrapping specified <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> with <a href="P_MsgPack_Packer_DefaultCompatibilityOptions">DefaultCompatibilityOptions</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Packer_Create_2">Create(Stream, PackerCompatibilityOptions, Boolean)</a></td><td>
Create standard Safe Packer instancde wrapping specified <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> with specified <a href="T_MsgPack_PackerCompatibilityOptions">PackerCompatibilityOptions</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Dispose">Dispose()</a></td><td>
Clean up internal resources.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_Dispose_1">Dispose(Boolean)</a></td><td>
When overridden by derived class, release all unmanaged resources, optionally release managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack">Pack(Boolean)</a></td><td>
Packs <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a> value to current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_1">Pack(Byte)</a></td><td>
Packs <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> value to current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_2">Pack(Double)</a></td><td>
Packs <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_self">Double</a> value to current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_3">Pack(Int16)</a></td><td>
Packs <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_self">Int16</a> value to current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_4">Pack(Int32)</a></td><td>
Packs <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a> value to current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_5">Pack(Int64)</a></td><td>
Packs <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a> value to current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_6">Pack(Nullable(Boolean))</a></td><td>
Pack nullable <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_7">Pack(Nullable(Byte))</a></td><td>
Pack nullable <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_8">Pack(Nullable(Double))</a></td><td>
Pack nullable <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_self">Double</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_9">Pack(Nullable(Int16))</a></td><td>
Pack nullable <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_self">Int16</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_10">Pack(Nullable(Int32))</a></td><td>
Pack nullable <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_11">Pack(Nullable(Int64))</a></td><td>
Pack nullable <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_12">Pack(Nullable(SByte))</a></td><td>
Pack nullable <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">SByte</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_13">Pack(Nullable(Single))</a></td><td>
Pack nullable <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_self">Single</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_14">Pack(Nullable(UInt16))</a></td><td>
Pack nullable <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_self">UInt16</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_15">Pack(Nullable(UInt32))</a></td><td>
Pack nullable <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_self">UInt32</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_16">Pack(Nullable(UInt64))</a></td><td>
Pack nullable <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_self">UInt64</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_17">Pack(SByte)</a></td><td>
Packs <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">SByte</a> value to current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_18">Pack(Single)</a></td><td>
Packs <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_self">Single</a> value to current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_19">Pack(UInt16)</a></td><td>
Packs <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_self">UInt16</a> value to current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_20">Pack(UInt32)</a></td><td>
Packs <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_self">UInt32</a> value to current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_Pack_21">Pack(UInt64)</a></td><td>
Packs <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_self">UInt64</a> value to current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackArrayHeader">PackArrayHeader(Int32)</a></td><td>
Bookkeep array length to be packed on current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackArrayHeader__1">PackArrayHeader(TItem)(IList(TItem))</a></td><td>
Bookkeep collection count to be packed on current stream.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_PackArrayHeaderCore">PackArrayHeaderCore</a></td><td>
Bookkeep array length to be packed on current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackBinary">PackBinary(Byte[])</a></td><td>
Packs specified byte array to current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackBinary_1">PackBinary(IEnumerable(Byte))</a></td><td>
Packs specified byte stream to current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackBinary_2">PackBinary(IList(Byte))</a></td><td>
Packs specified byte stream to current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackBinaryHeader">PackBinaryHeader</a></td><td>
Bookkeep byte length to be packed on current stream as the bytes do not represent well formed encoded string.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_PackBinaryHeaderCore">PackBinaryHeaderCore</a></td><td>
Bookkeep byte length to be packed on current stream as the bytes do not represent well formed encoded string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackExtendedTypeValue">PackExtendedTypeValue(MessagePackExtendedTypeObject)</a></td><td>
Packs an extended type value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackExtendedTypeValue_1">PackExtendedTypeValue(Byte, Byte[])</a></td><td>
Packs an extended type value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackMapHeader">PackMapHeader(Int32)</a></td><td>
Bookkeep dictionary items count to be packed on current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackMapHeader__2">PackMapHeader(TKey, TValue)(IDictionary(TKey, TValue))</a></td><td>
Bookkeep dictionary count to be packed on current stream.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_PackMapHeaderCore">PackMapHeaderCore</a></td><td>
Bookkeep dictionary items count to be packed on current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackNull">PackNull</a></td><td>
Packs a null value to current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackRaw">PackRaw(Byte[])</a></td><td>
Packs specified byte array to current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackRaw_1">PackRaw(IEnumerable(Byte))</a></td><td>
Packs specified byte stream to current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackRaw_2">PackRaw(IList(Byte))</a></td><td>
Packs specified byte stream to current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackRawBody">PackRawBody(Byte[])</a></td><td>
Packs specified byte array to current stream without any header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackRawBody_1">PackRawBody(IEnumerable(Byte))</a></td><td>
Packs specified byte sequence to current stream without any header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackRawHeader">PackRawHeader</a></td><td> **Obsolete. **
Bookkeep byte length to be packed on current stream.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_PackRawHeaderCore">PackRawHeaderCore</a></td><td> **Obsolete. **
Bookkeep byte length to be packed on current stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackString">PackString(IEnumerable(Char))</a></td><td>
Packs specified char stream to current stream with UTF-8 <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackString_2">PackString(String)</a></td><td>
Packs specified string to current stream with UTF-8 <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackString_1">PackString(IEnumerable(Char), Encoding)</a></td><td>
Packs specified char stream to current stream with specified <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackString_3">PackString(String, Encoding)</a></td><td>
Packs specified string to current stream with specified <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_PackStringCore">PackStringCore(IEnumerable(Char), Encoding)</a></td><td>
Packs specified char stream to current stream with specified <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_PackStringCore_1">PackStringCore(String, Encoding)</a></td><td>
Packs specified string to current stream with specified <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Packer_PackStringHeader">PackStringHeader</a></td><td>
Bookkeep byte length to be packed on current stream as the bytes may represent well formed encoded string.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_PackStringHeaderCore">PackStringHeaderCore</a></td><td>
Bookkeep byte length to be packed on current stream as the bytes may represent well formed encoded string.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_SeekTo">SeekTo</a></td><td>
When overridden by derived class, change current position to specified offset.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_TryPackInt16">TryPackInt16</a></td><td>
Try packs <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_self">Int16</a> value to current stream strictly.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_TryPackInt32">TryPackInt32</a></td><td>
Try packs <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a> value to current stream strictly.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_TryPackInt64">TryPackInt64</a></td><td>
Try packs <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a> value to current stream strictly.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_TryPackInt8">TryPackInt8</a></td><td>
Try packs <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">SByte</a> value to current stream strictly.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_TryPackTinySignedInteger">TryPackTinySignedInteger</a></td><td>
Try packs <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">SByte</a> value to current stream as tiny fix num.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_TryPackTinyUnsignedInteger">TryPackTinyUnsignedInteger</a></td><td>
Try packs <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> value to current stream as tiny fix num.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_TryPackUInt16">TryPackUInt16</a></td><td>
Try packs <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_self">UInt16</a> value to current stream strictly.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_TryPackUInt32">TryPackUInt32</a></td><td>
Try packs <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_self">UInt32</a> value to current stream strictly.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_TryPackUInt64">TryPackUInt64</a></td><td>
Try packs <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_self">UInt64</a> value to current stream strictly.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_WriteByte">WriteByte</a></td><td>
When overridden by derived class, writes specified byte to stream using implementation specific manner.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_WriteBytes_1">WriteBytes(ICollection(Byte))</a></td><td>
Writes specified bytes to stream using implementation specific most efficient manner.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Packer_WriteBytes">WriteBytes(Byte[], Boolean)</a></td><td>
Writes specified bytes to stream using implementation specific most efficient manner.</td></tr></table>&nbsp;
<a href="#packer-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_PackerUnpackerExtensions_Pack__1_2">Pack(T)(T)</a></td><td>Overloaded.  
Packs specified value with the default context.
 (Defined by <a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_PackerUnpackerExtensions_Pack__1">Pack(T)(IEnumerable(T))</a></td><td>Overloaded.  
Packs specified collection with the default context.
 (Defined by <a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_PackerUnpackerExtensions_Pack__1_3">Pack(T)(T, SerializationContext)</a></td><td>Overloaded.  
Packs specified value with the specified context.
 (Defined by <a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_PackerUnpackerExtensions_Pack__1_1">Pack(T)(IEnumerable(T), SerializationContext)</a></td><td>Overloaded.  
Packs specified value with the specified context.
 (Defined by <a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_PackerUnpackerExtensions_PackArray__1">PackArray(T)(IEnumerable(T))</a></td><td>Overloaded.  
Packs specified collection with the default context.
 (Defined by <a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_PackerUnpackerExtensions_PackArray__1_1">PackArray(T)(IEnumerable(T), SerializationContext)</a></td><td>Overloaded.  
Packs specified collection with the specified context.
 (Defined by <a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_PackerUnpackerExtensions_PackCollection__1">PackCollection(T)(IEnumerable(T))</a></td><td>Overloaded.  
Packs specified collection with the default context.
 (Defined by <a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_PackerUnpackerExtensions_PackCollection__1_1">PackCollection(T)(IEnumerable(T), SerializationContext)</a></td><td>Overloaded.  
Packs specified collection with the specified context.
 (Defined by <a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_PackerUnpackerExtensions_PackDictionary__2">PackDictionary(TKey, TValue)(IDictionary(TKey, TValue))</a></td><td>Overloaded.  
Packs specified dictionary with the default context.
 (Defined by <a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_PackerUnpackerExtensions_PackDictionary__2_1">PackDictionary(TKey, TValue)(IDictionary(TKey, TValue), SerializationContext)</a></td><td>Overloaded.  
Packs specified dictionary with the specified context.
 (Defined by <a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_PackerUnpackerExtensions_PackMap__2">PackMap(TKey, TValue)(IDictionary(TKey, TValue))</a></td><td>Overloaded.  
Packs specified dictionary with the default context.
 (Defined by <a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_PackerUnpackerExtensions_PackMap__2_1">PackMap(TKey, TValue)(IDictionary(TKey, TValue), SerializationContext)</a></td><td>Overloaded.  
Packs specified dictionary with the specified context.
 (Defined by <a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_PackerUnpackerExtensions_PackObject">PackObject(Object)</a></td><td>Overloaded.  
Packs specified value with the default context.
 (Defined by <a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_PackerUnpackerExtensions_PackObject_1">PackObject(Object, SerializationContext)</a></td><td>Overloaded.  
Packs specified value with the specified context.
 (Defined by <a href="T_MsgPack_PackerUnpackerExtensions">PackerUnpackerExtensions</a>.)</td></tr></table>&nbsp;
<a href="#packer-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack">MsgPack Namespace</a><br />