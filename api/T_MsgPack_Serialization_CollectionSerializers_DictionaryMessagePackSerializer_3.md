# DictionaryMessagePackSerializer(*TDictionary*, *TKey*, *TValue*) Class
 

Provides basic features for generic <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_self">IDictionary(TKey, TValue)</a> serializers.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;<a href="T_MsgPack_Serialization_MessagePackSerializer_1">MsgPack.Serialization.MessagePackSerializer</a>(*TDictionary*)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3">MsgPack.Serialization.CollectionSerializers.DictionaryMessagePackSerializerBase</a>(*TDictionary*, *TKey*, *TValue*)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MsgPack.Serialization.CollectionSerializers.DictionaryMessagePackSerializer(TDictionary, TKey, TValue)<br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public abstract class DictionaryMessagePackSerializer<TDictionary, TKey, TValue> : DictionaryMessagePackSerializerBase<TDictionary, TKey, TValue>
where TDictionary : Object, IDictionary<TKey, TValue>

```

**VB**<br />
``` VB
Public MustInherit Class DictionaryMessagePackSerializer(Of TDictionary As {Object, IDictionary(Of TKey, TValue)}, TKey, TValue)
	Inherits DictionaryMessagePackSerializerBase(Of TDictionary, TKey, TValue)
```

**VB Usage**<br />
``` VB Usage
Dim instance As DictionaryMessagePackSerializer(Of TDictionary, TKey, TValue)
```

**C++**<br />
``` C++
generic<typename TDictionary, typename TKey, typename TValue>
where TDictionary : Object, IDictionary<TKey, TValue>
public ref class DictionaryMessagePackSerializer abstract : public DictionaryMessagePackSerializerBase<TDictionary, TKey, TValue>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type DictionaryMessagePackSerializer<'TDictionary, 'TKey, 'TValue when 'TDictionary : Object and IDictionary<'TKey, 'TValue>> =  
    class
        inherit DictionaryMessagePackSerializerBase<'TDictionary, 'TKey, 'TValue>
    end
```


#### Type Parameters
&nbsp;<dl><dt>TDictionary</dt><dd>The type of the dictionary.</dd><dt>TKey</dt><dd>The type of the key of dictionary.</dd><dt>TValue</dt><dd>The type of the value of dictionary.</dd></dl>&nbsp;
The DictionaryMessagePackSerializer(TDictionary, TKey, TValue) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializer_3__ctor">DictionaryMessagePackSerializer(TDictionary, TKey, TValue)</a></td><td>
Initializes a new instance of the DictionaryMessagePackSerializer(TDictionary, TKey, TValue) class.</td></tr></table>&nbsp;
<a href="#dictionarymessagepackserializer(*tdictionary*,-*tkey*,-*tvalue*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MsgPack_Serialization_MessagePackSerializer_1_OwnerContext">OwnerContext</a></td><td>
Gets a <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which owns this serializer.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MsgPack_Serialization_MessagePackSerializer_1_PackerCompatibilityOptions">PackerCompatibilityOptions</a></td><td>
Gets the packer compatibility options for this instance.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr></table>&nbsp;
<a href="#dictionarymessagepackserializer(*tdictionary*,-*tkey*,-*tvalue*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializer_3_AddItem">AddItem</a></td><td>
Adds the deserialized item to the collection on *TDictionary* specific manner to implement <a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3_UnpackToCore">UnpackToCore(Unpacker, TDictionary)</a>.
 (Overrides <a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3_AddItem">DictionaryMessagePackSerializerBase(TDictionary, TKey, TValue).AddItem(TDictionary, TKey, TValue)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3_CreateInstance">CreateInstance</a></td><td>
Creates a new collection instance with specified initial capacity.
 (Inherited from <a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3">DictionaryMessagePackSerializerBase(TDictionary, TKey, TValue)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializer_3_GetCount">GetCount</a></td><td>
Returns count of the dictionary.
 (Overrides <a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3_GetCount">DictionaryMessagePackSerializerBase(TDictionary, TKey, TValue).GetCount(TDictionary)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_Pack">Pack</a></td><td>
Serializes specified object to the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackSingleObject">PackSingleObject</a></td><td>
Serializes specified object to the array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackTo">PackTo</a></td><td>
Serializes specified object with specified <a href="T_MsgPack_Packer">Packer</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3_PackToCore">PackToCore</a></td><td>
Serializes specified object with specified <a href="T_MsgPack_Packer">Packer</a>.
 (Inherited from <a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3">DictionaryMessagePackSerializerBase(TDictionary, TKey, TValue)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_Unpack">Unpack</a></td><td>
Deserialize object from the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackFrom">UnpackFrom</a></td><td>
Deserializes object with specified <a href="T_MsgPack_Unpacker">Unpacker</a>.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3_UnpackFromCore">UnpackFromCore</a></td><td>
Deserializes object with specified <a href="T_MsgPack_Unpacker">Unpacker</a>.
 (Inherited from <a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3">DictionaryMessagePackSerializerBase(TDictionary, TKey, TValue)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackNil">UnpackNil</a></td><td>
Unpacks the nil value.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackSingleObject">UnpackSingleObject</a></td><td>
Deserializes a single object from the array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> which contains a serialized object.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackTo">UnpackTo</a></td><td>
Deserializes collection items with specified <a href="T_MsgPack_Unpacker">Unpacker</a> and stores them to *collection*.
 (Inherited from <a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3_UnpackToCore">UnpackToCore</a></td><td>
Deserializes collection items with specified <a href="T_MsgPack_Unpacker">Unpacker</a> and stores them to *collection*.
 (Inherited from <a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3">DictionaryMessagePackSerializerBase(TDictionary, TKey, TValue)</a>.)</td></tr></table>&nbsp;
<a href="#dictionarymessagepackserializer(*tdictionary*,-*tkey*,-*tvalue*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers Namespace</a><br />