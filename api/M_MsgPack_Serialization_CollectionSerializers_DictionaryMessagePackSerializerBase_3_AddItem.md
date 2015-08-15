# DictionaryMessagePackSerializerBase(*TDictionary*, *TKey*, *TValue*).AddItem Method 
 

When implemented by derive class, adds the deserialized item to the collection on *TDictionary* specific manner to implement <a href="M_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3_UnpackToCore">UnpackToCore(Unpacker, TDictionary)</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected virtual void AddItem(
	TDictionary dictionary,
	TKey key,
	TValue value
)
```

**VB**<br />
``` VB
Protected Overridable Sub AddItem ( 
	dictionary As TDictionary,
	key As TKey,
	value As TValue
)
```

**VB Usage**<br />
``` VB Usage
Dim dictionary As TDictionary
Dim key As TKey
Dim value As TValue

Me.AddItem(dictionary, key, value)
```

**C++**<br />
``` C++
protected:
virtual void AddItem(
	TDictionary dictionary, 
	TKey key, 
	TValue value
)
```

**F#**<br />
``` F#
abstract AddItem : 
        dictionary : 'TDictionary * 
        key : 'TKey * 
        value : 'TValue -> unit 
override AddItem : 
        dictionary : 'TDictionary * 
        key : 'TKey * 
        value : 'TValue -> unit 
```


#### Parameters
&nbsp;<dl><dt>dictionary</dt><dd>Type: <a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3">*TDictionary*</a><br />The dictionary to be added.</dd><dt>key</dt><dd>Type: <a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3">*TKey*</a><br />The key to be added.</dd><dt>value</dt><dd>Type: <a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3">*TValue*</a><br />The value to be added.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_self">NotSupportedException</a></td><td>This implementation always throws it.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3">DictionaryMessagePackSerializerBase(TDictionary, TKey, TValue) Class</a><br /><a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers Namespace</a><br />