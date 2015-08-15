# DictionaryMessagePackSerializerBase(*TDictionary*, *TKey*, *TValue*).UnpackToCore Method 
 

Deserializes collection items with specified <a href="T_MsgPack_Unpacker">Unpacker</a> and stores them to *collection*.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected override sealed void UnpackToCore(
	Unpacker unpacker,
	TDictionary collection
)
```

**VB**<br />
``` VB
Protected Overrides NotOverridable Sub UnpackToCore ( 
	unpacker As Unpacker,
	collection As TDictionary
)
```

**VB Usage**<br />
``` VB Usage
Dim unpacker As Unpacker
Dim collection As TDictionary

Me.UnpackToCore(unpacker, collection)
```

**C++**<br />
``` C++
protected:
virtual void UnpackToCore(
	Unpacker^ unpacker, 
	TDictionary collection
) override sealed
```

**F#**<br />
``` F#
abstract UnpackToCore : 
        unpacker : Unpacker * 
        collection : 'TDictionary -> unit 
override UnpackToCore : 
        unpacker : Unpacker * 
        collection : 'TDictionary -> unit 
```


#### Parameters
&nbsp;<dl><dt>unpacker</dt><dd>Type: <a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br /><a href="T_MsgPack_Unpacker">Unpacker</a> which unpacks values of resulting object tree. This value will not be `null`.</dd><dt>collection</dt><dd>Type: <a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3">*TDictionary*</a><br />Collection that the items to be stored. This value will not be `null`.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Failed to deserialize object due to invalid unpacker state, stream content, or so.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_self">NotSupportedException</a></td><td>*TDictionary* is not collection.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3">DictionaryMessagePackSerializerBase(TDictionary, TKey, TValue) Class</a><br /><a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers Namespace</a><br />