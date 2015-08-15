# DictionaryMessagePackSerializerBase(*TDictionary*, *TKey*, *TValue*) Class
 

Provides common features for generic dictionary serializers.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;<a href="T_MsgPack_Serialization_MessagePackSerializer_1">MsgPack.Serialization.MessagePackSerializer</a>(*TDictionary*)<br />&nbsp;&nbsp;&nbsp;&nbsp;MsgPack.Serialization.CollectionSerializers.DictionaryMessagePackSerializerBase(TDictionary, TKey, TValue)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializer_3">MsgPack.Serialization.CollectionSerializers.DictionaryMessagePackSerializer(TDictionary, TKey, TValue)</a><br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public abstract class DictionaryMessagePackSerializerBase<TDictionary, TKey, TValue> : MessagePackSerializer<TDictionary>, 
	ICollectionInstanceFactory
where TDictionary : Object, IEnumerable<KeyValuePair<TKey, TValue>>

```

**VB**<br />
``` VB
Public MustInherit Class DictionaryMessagePackSerializerBase(Of TDictionary As {Object, IEnumerable(Of KeyValuePair(Of TKey, TValue))}, TKey, TValue)
	Inherits MessagePackSerializer(Of TDictionary)
	Implements ICollectionInstanceFactory
```

**VB Usage**<br />
``` VB Usage
Dim instance As DictionaryMessagePackSerializerBase(Of TDictionary, TKey, TValue)
```

**C++**<br />
``` C++
generic<typename TDictionary, typename TKey, typename TValue>
where TDictionary : Object, IEnumerable<KeyValuePair<TKey, TValue>>
public ref class DictionaryMessagePackSerializerBase abstract : public MessagePackSerializer<TDictionary>, 
	ICollectionInstanceFactory
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type DictionaryMessagePackSerializerBase<'TDictionary, 'TKey, 'TValue when 'TDictionary : Object and IEnumerable<KeyValuePair<'TKey, 'TValue>>> =  
    class
        inherit MessagePackSerializer<'TDictionary>
        interface ICollectionInstanceFactory
    end
```


#### Type Parameters
&nbsp;<dl><dt>TDictionary</dt><dd>The type of the dictionary.</dd><dt>TKey</dt><dd>The type of the key of dictionary.</dd><dt>TValue</dt><dd>The type of the value of dictionary.</dd></dl>&nbsp;
The DictionaryMessagePackSerializerBase(TDictionary, TKey, TValue) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3__ctor">DictionaryMessagePackSerializerBase(TDictionary, TKey, TValue)</a></td><td>
Initializes a new instance of the DictionaryMessagePackSerializerBase(TDictionary, TKey, TValue) class.</td></tr></table>&nbsp;
<a href="#dictionarymessagepackserializerbase(*tdictionary*,-*tkey*,-*tvalue*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MsgPack_Serialization_MessagePackSerializer_1_OwnerContext">OwnerContext</a></td><td>
Gets a <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which owns this serializer.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MsgPack_Serialization_MessagePackSerializer_1_PackerCompatibilityOptions">PackerCompatibilityOptions</a></td><td>
Gets the packer compatibility options for this instance.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr></table>&nbsp;
<a href="#dictionarymessagepackserializerbase(*tdictionary*,-*tkey*,-*tvalue*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3_AddItem">AddItem</a></td><td>
When implemented by derive class, adds the deserialized item to the collection on *TDictionary* specific manner to implement <a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3_UnpackToCore">UnpackToCore(Unpacker, TDictionary)</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3_CreateInstance">CreateInstance</a></td><td>
Creates a new collection instance with specified initial capacity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3_GetCount">GetCount</a></td><td>
When overridden in derived class, returns count of the dictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_Pack">Pack</a></td><td>
Serializes specified object to the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackSingleObject">PackSingleObject</a></td><td>
Serializes specified object to the array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackTo">PackTo</a></td><td>
Serializes specified object with specified <a href="T_MsgPack_Packer">Packer</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3_PackToCore">PackToCore</a></td><td>
Serializes specified object with specified <a href="T_MsgPack_Packer">Packer</a>.
 (Overrides <a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackToCore">MessagePackSerializer(T).PackToCore(Packer, T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_Unpack">Unpack</a></td><td>
Deserialize object from the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackFrom">UnpackFrom</a></td><td>
Deserializes object with specified <a href="T_MsgPack_Unpacker">Unpacker</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3_UnpackFromCore">UnpackFromCore</a></td><td>
Deserializes object with specified <a href="T_MsgPack_Unpacker">Unpacker</a>.
 (Overrides <a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackFromCore">MessagePackSerializer(T).UnpackFromCore(Unpacker)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackNil">UnpackNil</a></td><td>
Unpacks the nil value.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackSingleObject">UnpackSingleObject</a></td><td>
Deserializes a single object from the array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> which contains a serialized object.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackTo">UnpackTo</a></td><td>
Deserializes collection items with specified <a href="T_MsgPack_Unpacker">Unpacker</a> and stores them to *collection*.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3_UnpackToCore">UnpackToCore</a></td><td>
Deserializes collection items with specified <a href="T_MsgPack_Unpacker">Unpacker</a> and stores them to *collection*.
 (Overrides <a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackToCore">MessagePackSerializer(T).UnpackToCore(Unpacker, T)</a>.)</td></tr></table>&nbsp;
<a href="#dictionarymessagepackserializerbase(*tdictionary*,-*tkey*,-*tvalue*)-class">Back to Top</a>

## Remarks
This class provides framework to implement variable collection serializer, and this type seals some virtual members to maximize future backward compatibility. If you cannot use this class, you can implement your own serializer which inherits <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a> and implements <a href="T_MsgPack_Serialization_CollectionSerializers_ICollectionInstanceFactory">ICollectionInstanceFactory</a>.

## See Also


#### Reference
<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers Namespace</a><br />