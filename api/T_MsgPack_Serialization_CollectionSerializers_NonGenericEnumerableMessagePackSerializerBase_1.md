# NonGenericEnumerableMessagePackSerializerBase(*TCollection*) Class
 

Provides basic features for non-dictionary non-generic collection serializers.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;<a href="T_MsgPack_Serialization_MessagePackSerializer_1">MsgPack.Serialization.MessagePackSerializer</a>(*TCollection*)<br />&nbsp;&nbsp;&nbsp;&nbsp;MsgPack.Serialization.CollectionSerializers.NonGenericEnumerableMessagePackSerializerBase(TCollection)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MsgPack_Serialization_CollectionSerializers_NonGenericCollectionMessagePackSerializer_1">MsgPack.Serialization.CollectionSerializers.NonGenericCollectionMessagePackSerializer(TCollection)</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializer_1">MsgPack.Serialization.CollectionSerializers.NonGenericEnumerableMessagePackSerializer(TCollection)</a><br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public abstract class NonGenericEnumerableMessagePackSerializerBase<TCollection> : MessagePackSerializer<TCollection>, 
	ICollectionInstanceFactory
where TCollection : IEnumerable

```

**VB**<br />
``` VB
Public MustInherit Class NonGenericEnumerableMessagePackSerializerBase(Of TCollection As IEnumerable)
	Inherits MessagePackSerializer(Of TCollection)
	Implements ICollectionInstanceFactory
```

**VB Usage**<br />
``` VB Usage
Dim instance As NonGenericEnumerableMessagePackSerializerBase(Of TCollection)
```

**C++**<br />
``` C++
generic<typename TCollection>
where TCollection : IEnumerable
public ref class NonGenericEnumerableMessagePackSerializerBase abstract : public MessagePackSerializer<TCollection>, 
	ICollectionInstanceFactory
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type NonGenericEnumerableMessagePackSerializerBase<'TCollection when 'TCollection : IEnumerable> =  
    class
        inherit MessagePackSerializer<'TCollection>
        interface ICollectionInstanceFactory
    end
```


#### Type Parameters
&nbsp;<dl><dt>TCollection</dt><dd>The type of the collection.</dd></dl>&nbsp;
The NonGenericEnumerableMessagePackSerializerBase(TCollection) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1__ctor">NonGenericEnumerableMessagePackSerializerBase(TCollection)</a></td><td>
Initializes a new instance of the NonGenericEnumerableMessagePackSerializerBase(TCollection) class.</td></tr></table>&nbsp;
<a href="#nongenericenumerablemessagepackserializerbase(*tcollection*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MsgPack_Serialization_MessagePackSerializer_1_OwnerContext">OwnerContext</a></td><td>
Gets a <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which owns this serializer.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MsgPack_Serialization_MessagePackSerializer_1_PackerCompatibilityOptions">PackerCompatibilityOptions</a></td><td>
Gets the packer compatibility options for this instance.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr></table>&nbsp;
<a href="#nongenericenumerablemessagepackserializerbase(*tcollection*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1_AddItem">AddItem</a></td><td>
When implemented by derive class, adds the deserialized item to the collection on *TCollection* specific manner to implement <a href="M_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1_UnpackToCore">UnpackToCore(Unpacker, TCollection)</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1_CreateInstance">CreateInstance</a></td><td>
Creates a new collection instance with specified initial capacity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_Pack">Pack</a></td><td>
Serializes specified object to the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackSingleObject">PackSingleObject</a></td><td>
Serializes specified object to the array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackTo">PackTo</a></td><td>
Serializes specified object with specified <a href="T_MsgPack_Packer">Packer</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackToCore">PackToCore</a></td><td>
Serializes specified object with specified <a href="T_MsgPack_Packer">Packer</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_Unpack">Unpack</a></td><td>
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
 (Overrides <a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackToCore">MessagePackSerializer(T).UnpackToCore(Unpacker, T)</a>.)</td></tr></table>&nbsp;
<a href="#nongenericenumerablemessagepackserializerbase(*tcollection*)-class">Back to Top</a>

## Remarks
This class provides framework to implement variable collection serializer, and this type seals some virtual members to maximize future backward compatibility. If you cannot use this class, you can implement your own serializer which inherits <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> and implements <a href="T_MsgPack_Serialization_CollectionSerializers_ICollectionInstanceFactory">ICollectionInstanceFactory</a>.

## See Also


#### Reference
<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers Namespace</a><br />