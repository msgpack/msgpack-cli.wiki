# MessagePackSerializer(*T*) Class
 

Defines base contract for object serialization.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;MsgPack.Serialization.MessagePackSerializer(T)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3">MsgPack.Serialization.CollectionSerializers.DictionaryMessagePackSerializerBase(TDictionary, TKey, TValue)</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MsgPack_Serialization_CollectionSerializers_EnumerableMessagePackSerializerBase_2">MsgPack.Serialization.CollectionSerializers.EnumerableMessagePackSerializerBase(TCollection, TItem)</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MsgPack_Serialization_CollectionSerializers_NonGenericDictionaryMessagePackSerializer_1">MsgPack.Serialization.CollectionSerializers.NonGenericDictionaryMessagePackSerializer(TDictionary)</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1">MsgPack.Serialization.CollectionSerializers.NonGenericEnumerableMessagePackSerializerBase(TCollection)</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MsgPack_Serialization_EnumMessagePackSerializer_1">MsgPack.Serialization.EnumMessagePackSerializer(TEnum)</a><br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public abstract class MessagePackSerializer<T> : IMessagePackSingleObjectSerializer, 
	IMessagePackSerializer

```

**VB**<br />
``` VB
Public MustInherit Class MessagePackSerializer(Of T)
	Implements IMessagePackSingleObjectSerializer, IMessagePackSerializer
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackSerializer(Of T)
```

**C++**<br />
``` C++
generic<typename T>
public ref class MessagePackSerializer abstract : IMessagePackSingleObjectSerializer, 
	IMessagePackSerializer
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type MessagePackSerializer<'T> =  
    class
        interface IMessagePackSingleObjectSerializer
        interface IMessagePackSerializer
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Target type.</dd></dl>&nbsp;
The MessagePackSerializer(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1__ctor">MessagePackSerializer(T)()</a></td><td> **Obsolete. **
Initializes a new instance of the MessagePackSerializer(T) class with Classic.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1__ctor_1">MessagePackSerializer(T)(PackerCompatibilityOptions)</a></td><td> **Obsolete. **
Initializes a new instance of the MessagePackSerializer(T) class with default context..</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1__ctor_2">MessagePackSerializer(T)(SerializationContext)</a></td><td>
Initializes a new instance of the MessagePackSerializer(T) class.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1__ctor_3">MessagePackSerializer(T)(SerializationContext, PackerCompatibilityOptions)</a></td><td>
Initializes a new instance of the MessagePackSerializer(T) class with explicitly specified compatibility option.</td></tr></table>&nbsp;
<a href="#messagepackserializer(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MsgPack_Serialization_MessagePackSerializer_1_OwnerContext">OwnerContext</a></td><td>
Gets a <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which owns this serializer.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MsgPack_Serialization_MessagePackSerializer_1_PackerCompatibilityOptions">PackerCompatibilityOptions</a></td><td>
Gets the packer compatibility options for this instance.</td></tr></table>&nbsp;
<a href="#messagepackserializer(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_Pack">Pack</a></td><td>
Serializes specified object to the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackSingleObject">PackSingleObject</a></td><td>
Serializes specified object to the array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackTo">PackTo</a></td><td>
Serializes specified object with specified <a href="T_MsgPack_Packer">Packer</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackToCore">PackToCore</a></td><td>
Serializes specified object with specified <a href="T_MsgPack_Packer">Packer</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_Unpack">Unpack</a></td><td>
Deserialize object from the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackFrom">UnpackFrom</a></td><td>
Deserializes object with specified <a href="T_MsgPack_Unpacker">Unpacker</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackFromCore">UnpackFromCore</a></td><td>
Deserializes object with specified <a href="T_MsgPack_Unpacker">Unpacker</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackNil">UnpackNil</a></td><td>
Unpacks the nil value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackSingleObject">UnpackSingleObject</a></td><td>
Deserializes a single object from the array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> which contains a serialized object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackTo">UnpackTo</a></td><td>
Deserializes collection items with specified <a href="T_MsgPack_Unpacker">Unpacker</a> and stores them to *collection*.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackToCore">UnpackToCore</a></td><td>
Deserializes collection items with specified <a href="T_MsgPack_Unpacker">Unpacker</a> and stores them to *collection*.</td></tr></table>&nbsp;
<a href="#messagepackserializer(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializerExtensions_Pack">Pack(Stream, Object)</a></td><td>Overloaded.  
Serializes specified object to the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> with default <a href="T_MsgPack_PackerCompatibilityOptions">PackerCompatibilityOptions</a>.
 (Defined by <a href="T_MsgPack_Serialization_MessagePackSerializerExtensions">MessagePackSerializerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializerExtensions_Pack_1">Pack(Stream, Object, PackerCompatibilityOptions)</a></td><td>Overloaded.  
Serializes specified object to the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.
 (Defined by <a href="T_MsgPack_Serialization_MessagePackSerializerExtensions">MessagePackSerializerExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializerExtensions_Unpack">Unpack</a></td><td>
Deserialize object from the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.
 (Defined by <a href="T_MsgPack_Serialization_MessagePackSerializerExtensions">MessagePackSerializerExtensions</a>.)</td></tr></table>&nbsp;
<a href="#messagepackserializer(*t*)-class">Back to Top</a>

## Remarks

This class implements strongly typed serialization and deserialization.

When the underlying stream does not contain strongly typed or contains dynamically typed objects, you should use <a href="T_MsgPack_Unpacker">Unpacker</a> directly and take advantage of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.


## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br /><a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br /><a href="T_MsgPack_Unpacking">MsgPack.Unpacking</a><br />