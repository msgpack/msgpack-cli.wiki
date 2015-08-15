# CollectionMessagePackSerializer(*TCollection*, *TItem*) Class
 

Provides common implementation of <a href="T_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializerBase_2">CollectionMessagePackSerializerBase(TCollection, TItem)</a> for collection types which implement <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_self">ICollection(T)</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;<a href="T_MsgPack_Serialization_MessagePackSerializer_1">MsgPack.Serialization.MessagePackSerializer</a>(*TCollection*)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MsgPack_Serialization_CollectionSerializers_EnumerableMessagePackSerializerBase_2">MsgPack.Serialization.CollectionSerializers.EnumerableMessagePackSerializerBase</a>(*TCollection*, *TItem*)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializerBase_2">MsgPack.Serialization.CollectionSerializers.CollectionMessagePackSerializerBase</a>(*TCollection*, *TItem*)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MsgPack.Serialization.CollectionSerializers.CollectionMessagePackSerializer(TCollection, TItem)<br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public abstract class CollectionMessagePackSerializer<TCollection, TItem> : CollectionMessagePackSerializerBase<TCollection, TItem>
where TCollection : Object, ICollection<TItem>

```

**VB**<br />
``` VB
Public MustInherit Class CollectionMessagePackSerializer(Of TCollection As {Object, ICollection(Of TItem)}, TItem)
	Inherits CollectionMessagePackSerializerBase(Of TCollection, TItem)
```

**VB Usage**<br />
``` VB Usage
Dim instance As CollectionMessagePackSerializer(Of TCollection, TItem)
```

**C++**<br />
``` C++
generic<typename TCollection, typename TItem>
where TCollection : Object, ICollection<TItem>
public ref class CollectionMessagePackSerializer abstract : public CollectionMessagePackSerializerBase<TCollection, TItem>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type CollectionMessagePackSerializer<'TCollection, 'TItem when 'TCollection : Object and ICollection<'TItem>> =  
    class
        inherit CollectionMessagePackSerializerBase<'TCollection, 'TItem>
    end
```


#### Type Parameters
&nbsp;<dl><dt>TCollection</dt><dd>The type of the collection.</dd><dt>TItem</dt><dd>The type of the item of collection.</dd></dl>&nbsp;
The CollectionMessagePackSerializer(TCollection, TItem) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializer_2__ctor">CollectionMessagePackSerializer(TCollection, TItem)</a></td><td>
Initializes a new instance of the CollectionMessagePackSerializer(TCollection, TItem) class.</td></tr></table>&nbsp;
<a href="#collectionmessagepackserializer(*tcollection*,-*titem*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MsgPack_Serialization_MessagePackSerializer_1_OwnerContext">OwnerContext</a></td><td>
Gets a <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which owns this serializer.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MsgPack_Serialization_MessagePackSerializer_1_PackerCompatibilityOptions">PackerCompatibilityOptions</a></td><td>
Gets the packer compatibility options for this instance.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr></table>&nbsp;
<a href="#collectionmessagepackserializer(*tcollection*,-*titem*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializer_2_AddItem">AddItem</a></td><td>
Adds the deserialized item to the collection on *TCollection* specific manner to implement <a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackToCore">UnpackToCore(Unpacker, T)</a>.
 (Overrides <a href="M_MsgPack_Serialization_CollectionSerializers_EnumerableMessagePackSerializerBase_2_AddItem">EnumerableMessagePackSerializerBase(TCollection, TItem).AddItem(TCollection, TItem)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_EnumerableMessagePackSerializerBase_2_CreateInstance">CreateInstance</a></td><td>
Creates a new collection instance with specified initial capacity.
 (Inherited from <a href="T_MsgPack_Serialization_CollectionSerializers_EnumerableMessagePackSerializerBase_2">EnumerableMessagePackSerializerBase(TCollection, TItem)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializer_2_GetCount">GetCount</a></td><td>
Returns count of the collection.
 (Overrides <a href="M_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializerBase_2_GetCount">CollectionMessagePackSerializerBase(TCollection, TItem).GetCount(TCollection)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_Pack">Pack</a></td><td>
Serializes specified object to the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackSingleObject">PackSingleObject</a></td><td>
Serializes specified object to the array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackTo">PackTo</a></td><td>
Serializes specified object with specified <a href="T_MsgPack_Packer">Packer</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializerBase_2_PackToCore">PackToCore</a></td><td>
Serializes specified object with specified <a href="T_MsgPack_Packer">Packer</a>.
 (Inherited from <a href="T_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializerBase_2">CollectionMessagePackSerializerBase(TCollection, TItem)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_Unpack">Unpack</a></td><td>
Deserialize object from the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackFrom">UnpackFrom</a></td><td>
Deserializes object with specified <a href="T_MsgPack_Unpacker">Unpacker</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializerBase_2_UnpackFromCore">UnpackFromCore</a></td><td>
Deserializes object with specified <a href="T_MsgPack_Unpacker">Unpacker</a>.
 (Inherited from <a href="T_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializerBase_2">CollectionMessagePackSerializerBase(TCollection, TItem)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackNil">UnpackNil</a></td><td>
Unpacks the nil value.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackSingleObject">UnpackSingleObject</a></td><td>
Deserializes a single object from the array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> which contains a serialized object.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackTo">UnpackTo</a></td><td>
Deserializes collection items with specified <a href="T_MsgPack_Unpacker">Unpacker</a> and stores them to *collection*.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_EnumerableMessagePackSerializerBase_2_UnpackToCore">UnpackToCore</a></td><td>
Deserializes collection items with specified <a href="T_MsgPack_Unpacker">Unpacker</a> and stores them to *collection*.
 (Inherited from <a href="T_MsgPack_Serialization_CollectionSerializers_EnumerableMessagePackSerializerBase_2">EnumerableMessagePackSerializerBase(TCollection, TItem)</a>.)</td></tr></table>&nbsp;
<a href="#collectionmessagepackserializer(*tcollection*,-*titem*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers Namespace</a><br />