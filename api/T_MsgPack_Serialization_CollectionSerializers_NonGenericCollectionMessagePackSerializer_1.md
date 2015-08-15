# NonGenericCollectionMessagePackSerializer(*TCollection*) Class
 

Provides common implementation of <a href="T_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1">NonGenericEnumerableMessagePackSerializerBase(TCollection)</a> for collection types which implement <a href="http://msdn2.microsoft.com/en-us/library/b1ht6113" target="_self">ICollection</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;<a href="T_MsgPack_Serialization_MessagePackSerializer_1">MsgPack.Serialization.MessagePackSerializer</a>(*TCollection*)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1">MsgPack.Serialization.CollectionSerializers.NonGenericEnumerableMessagePackSerializerBase</a>(*TCollection*)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MsgPack.Serialization.CollectionSerializers.NonGenericCollectionMessagePackSerializer(TCollection)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MsgPack_Serialization_CollectionSerializers_NonGenericListMessagePackSerializer_1">MsgPack.Serialization.CollectionSerializers.NonGenericListMessagePackSerializer(TList)</a><br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public abstract class NonGenericCollectionMessagePackSerializer<TCollection> : NonGenericEnumerableMessagePackSerializerBase<TCollection>
where TCollection : ICollection

```

**VB**<br />
``` VB
Public MustInherit Class NonGenericCollectionMessagePackSerializer(Of TCollection As ICollection)
	Inherits NonGenericEnumerableMessagePackSerializerBase(Of TCollection)
```

**VB Usage**<br />
``` VB Usage
Dim instance As NonGenericCollectionMessagePackSerializer(Of TCollection)
```

**C++**<br />
``` C++
generic<typename TCollection>
where TCollection : ICollection
public ref class NonGenericCollectionMessagePackSerializer abstract : public NonGenericEnumerableMessagePackSerializerBase<TCollection>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type NonGenericCollectionMessagePackSerializer<'TCollection when 'TCollection : ICollection> =  
    class
        inherit NonGenericEnumerableMessagePackSerializerBase<'TCollection>
    end
```


#### Type Parameters
&nbsp;<dl><dt>TCollection</dt><dd>The type of the collection.</dd></dl>&nbsp;
The NonGenericCollectionMessagePackSerializer(TCollection) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_NonGenericCollectionMessagePackSerializer_1__ctor">NonGenericCollectionMessagePackSerializer(TCollection)</a></td><td>
Initializes a new instance of the NonGenericCollectionMessagePackSerializer(TCollection) class.</td></tr></table>&nbsp;
<a href="#nongenericcollectionmessagepackserializer(*tcollection*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MsgPack_Serialization_MessagePackSerializer_1_OwnerContext">OwnerContext</a></td><td>
Gets a <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which owns this serializer.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MsgPack_Serialization_MessagePackSerializer_1_PackerCompatibilityOptions">PackerCompatibilityOptions</a></td><td>
Gets the packer compatibility options for this instance.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr></table>&nbsp;
<a href="#nongenericcollectionmessagepackserializer(*tcollection*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1_AddItem">AddItem</a></td><td>
When implemented by derive class, adds the deserialized item to the collection on *TCollection* specific manner to implement <a href="M_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1_UnpackToCore">UnpackToCore(Unpacker, TCollection)</a>.
 (Inherited from <a href="T_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1">NonGenericEnumerableMessagePackSerializerBase(TCollection)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1_CreateInstance">CreateInstance</a></td><td>
Creates a new collection instance with specified initial capacity.
 (Inherited from <a href="T_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1">NonGenericEnumerableMessagePackSerializerBase(TCollection)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_Pack">Pack</a></td><td>
Serializes specified object to the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackSingleObject">PackSingleObject</a></td><td>
Serializes specified object to the array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackTo">PackTo</a></td><td>
Serializes specified object with specified <a href="T_MsgPack_Packer">Packer</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_NonGenericCollectionMessagePackSerializer_1_PackToCore">PackToCore</a></td><td>
Serializes specified object with specified <a href="T_MsgPack_Packer">Packer</a>.
 (Overrides <a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackToCore">MessagePackSerializer(T).PackToCore(Packer, T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_Unpack">Unpack</a></td><td>
Deserialize object from the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackFrom">UnpackFrom</a></td><td>
Deserializes object with specified <a href="T_MsgPack_Unpacker">Unpacker</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackFromCore">UnpackFromCore</a></td><td>
Deserializes object with specified <a href="T_MsgPack_Unpacker">Unpacker</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackNil">UnpackNil</a></td><td>
Unpacks the nil value.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackSingleObject">UnpackSingleObject</a></td><td>
Deserializes a single object from the array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> which contains a serialized object.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackTo">UnpackTo</a></td><td>
Deserializes collection items with specified <a href="T_MsgPack_Unpacker">Unpacker</a> and stores them to *collection*.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1_UnpackToCore">UnpackToCore</a></td><td>
Deserializes collection items with specified <a href="T_MsgPack_Unpacker">Unpacker</a> and stores them to *collection*.
 (Inherited from <a href="T_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1">NonGenericEnumerableMessagePackSerializerBase(TCollection)</a>.)</td></tr></table>&nbsp;
<a href="#nongenericcollectionmessagepackserializer(*tcollection*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers Namespace</a><br />