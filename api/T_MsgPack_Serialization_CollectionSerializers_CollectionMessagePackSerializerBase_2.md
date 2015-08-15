# CollectionMessagePackSerializerBase(*TCollection*, *TItem*) Class
 

Provides common implementation of <a href="T_MsgPack_Serialization_CollectionSerializers_EnumerableMessagePackSerializerBase_2">EnumerableMessagePackSerializerBase(TCollection, TItem)</a> for collection types which implement <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_self">ICollection(T)</a> or `IReadOnlyCollection{T}`.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;<a href="T_MsgPack_Serialization_MessagePackSerializer_1">MsgPack.Serialization.MessagePackSerializer</a>(*TCollection*)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MsgPack_Serialization_CollectionSerializers_EnumerableMessagePackSerializerBase_2">MsgPack.Serialization.CollectionSerializers.EnumerableMessagePackSerializerBase</a>(*TCollection*, *TItem*)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MsgPack.Serialization.CollectionSerializers.CollectionMessagePackSerializerBase(TCollection, TItem)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializer_2">MsgPack.Serialization.CollectionSerializers.CollectionMessagePackSerializer(TCollection, TItem)</a><br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public abstract class CollectionMessagePackSerializerBase<TCollection, TItem> : EnumerableMessagePackSerializerBase<TCollection, TItem>
where TCollection : Object, IEnumerable<TItem>

```

**VB**<br />
``` VB
Public MustInherit Class CollectionMessagePackSerializerBase(Of TCollection As {Object, IEnumerable(Of TItem)}, TItem)
	Inherits EnumerableMessagePackSerializerBase(Of TCollection, TItem)
```

**VB Usage**<br />
``` VB Usage
Dim instance As CollectionMessagePackSerializerBase(Of TCollection, TItem)
```

**C++**<br />
``` C++
generic<typename TCollection, typename TItem>
where TCollection : Object, IEnumerable<TItem>
public ref class CollectionMessagePackSerializerBase abstract : public EnumerableMessagePackSerializerBase<TCollection, TItem>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type CollectionMessagePackSerializerBase<'TCollection, 'TItem when 'TCollection : Object and IEnumerable<'TItem>> =  
    class
        inherit EnumerableMessagePackSerializerBase<'TCollection, 'TItem>
    end
```


#### Type Parameters
&nbsp;<dl><dt>TCollection</dt><dd>The type of the collection.</dd><dt>TItem</dt><dd>The type of the item of collection.</dd></dl>&nbsp;
The CollectionMessagePackSerializerBase(TCollection, TItem) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializerBase_2__ctor">CollectionMessagePackSerializerBase(TCollection, TItem)</a></td><td>
Initializes a new instance of the CollectionMessagePackSerializerBase(TCollection, TItem) class.</td></tr></table>&nbsp;
<a href="#collectionmessagepackserializerbase(*tcollection*,-*titem*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MsgPack_Serialization_MessagePackSerializer_1_OwnerContext">OwnerContext</a></td><td>
Gets a <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which owns this serializer.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MsgPack_Serialization_MessagePackSerializer_1_PackerCompatibilityOptions">PackerCompatibilityOptions</a></td><td>
Gets the packer compatibility options for this instance.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr></table>&nbsp;
<a href="#collectionmessagepackserializerbase(*tcollection*,-*titem*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_EnumerableMessagePackSerializerBase_2_AddItem">AddItem</a></td><td>
When implemented by derive class, adds the deserialized item to the collection on *TCollection* specific manner to implement <a href="M_MsgPack_Serialization_CollectionSerializers_EnumerableMessagePackSerializerBase_2_UnpackToCore">UnpackToCore(Unpacker, TCollection)</a>.
 (Inherited from <a href="T_MsgPack_Serialization_CollectionSerializers_EnumerableMessagePackSerializerBase_2">EnumerableMessagePackSerializerBase(TCollection, TItem)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_EnumerableMessagePackSerializerBase_2_CreateInstance">CreateInstance</a></td><td>
Creates a new collection instance with specified initial capacity.
 (Inherited from <a href="T_MsgPack_Serialization_CollectionSerializers_EnumerableMessagePackSerializerBase_2">EnumerableMessagePackSerializerBase(TCollection, TItem)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializerBase_2_GetCount">GetCount</a></td><td>
When overridden in derived class, returns count of the collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_Pack">Pack</a></td><td>
Serializes specified object to the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackSingleObject">PackSingleObject</a></td><td>
Serializes specified object to the array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackTo">PackTo</a></td><td>
Serializes specified object with specified <a href="T_MsgPack_Packer">Packer</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializerBase_2_PackToCore">PackToCore</a></td><td>
Serializes specified object with specified <a href="T_MsgPack_Packer">Packer</a>.
 (Overrides <a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackToCore">MessagePackSerializer(T).PackToCore(Packer, T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_Unpack">Unpack</a></td><td>
Deserialize object from the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackFrom">UnpackFrom</a></td><td>
Deserializes object with specified <a href="T_MsgPack_Unpacker">Unpacker</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializerBase_2_UnpackFromCore">UnpackFromCore</a></td><td>
Deserializes object with specified <a href="T_MsgPack_Unpacker">Unpacker</a>.
 (Overrides <a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackFromCore">MessagePackSerializer(T).UnpackFromCore(Unpacker)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackNil">UnpackNil</a></td><td>
Unpacks the nil value.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackSingleObject">UnpackSingleObject</a></td><td>
Deserializes a single object from the array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> which contains a serialized object.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackTo">UnpackTo</a></td><td>
Deserializes collection items with specified <a href="T_MsgPack_Unpacker">Unpacker</a> and stores them to *collection*.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_EnumerableMessagePackSerializerBase_2_UnpackToCore">UnpackToCore</a></td><td>
Deserializes collection items with specified <a href="T_MsgPack_Unpacker">Unpacker</a> and stores them to *collection*.
 (Inherited from <a href="T_MsgPack_Serialization_CollectionSerializers_EnumerableMessagePackSerializerBase_2">EnumerableMessagePackSerializerBase(TCollection, TItem)</a>.)</td></tr></table>&nbsp;
<a href="#collectionmessagepackserializerbase(*tcollection*,-*titem*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers Namespace</a><br />