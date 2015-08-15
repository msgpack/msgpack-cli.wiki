# DictionaryMessagePackSerializerBase(*TDictionary*, *TKey*, *TValue*).UnpackFromCore Method 
 

Deserializes object with specified <a href="T_MsgPack_Unpacker">Unpacker</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected override sealed TDictionary UnpackFromCore(
	Unpacker unpacker
)
```

**VB**<br />
``` VB
Protected Overrides NotOverridable Function UnpackFromCore ( 
	unpacker As Unpacker
) As TDictionary
```

**VB Usage**<br />
``` VB Usage
Dim unpacker As Unpacker
Dim returnValue As TDictionary

returnValue = Me.UnpackFromCore(unpacker)
```

**C++**<br />
``` C++
protected:
virtual TDictionary UnpackFromCore(
	Unpacker^ unpacker
) override sealed
```

**F#**<br />
``` F#
abstract UnpackFromCore : 
        unpacker : Unpacker -> 'TDictionary 
override UnpackFromCore : 
        unpacker : Unpacker -> 'TDictionary 
```


#### Parameters
&nbsp;<dl><dt>unpacker</dt><dd>Type: <a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br /><a href="T_MsgPack_Unpacker">Unpacker</a> which unpacks values of resulting object tree. This value will not be `null`.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3">*TDictionary*</a><br />Deserialized object.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Failed to deserialize object due to invalid unpacker state, stream content, or so.</td></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>Failed to deserialize object due to invalid unpacker state, stream content, or so.</td></tr><tr><td><a href="T_MsgPack_InvalidMessagePackStreamException">InvalidMessagePackStreamException</a></td><td>Failed to deserialize object due to invalid unpacker state, stream content, or so.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_self">NotSupportedException</a></td><td>*TDictionary* is abstract type.</td></tr></table>

## Remarks
This method invokes <a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3_CreateInstance">CreateInstance(Int32)</a>, and then fill deserialized items to resultong collection.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3">DictionaryMessagePackSerializerBase(TDictionary, TKey, TValue) Class</a><br /><a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers Namespace</a><br />