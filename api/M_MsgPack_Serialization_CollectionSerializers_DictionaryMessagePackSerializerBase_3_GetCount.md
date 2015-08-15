# DictionaryMessagePackSerializerBase(*TDictionary*, *TKey*, *TValue*).GetCount Method 
 

When overridden in derived class, returns count of the dictionary.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected abstract int GetCount(
	TDictionary dictionary
)
```

**VB**<br />
``` VB
Protected MustOverride Function GetCount ( 
	dictionary As TDictionary
) As Integer
```

**VB Usage**<br />
``` VB Usage
Dim dictionary As TDictionary
Dim returnValue As Integer

returnValue = Me.GetCount(dictionary)
```

**C++**<br />
``` C++
protected:
virtual int GetCount(
	TDictionary dictionary
) abstract
```

**F#**<br />
``` F#
abstract GetCount : 
        dictionary : 'TDictionary -> int 

```


#### Parameters
&nbsp;<dl><dt>dictionary</dt><dd>Type: <a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3">*TDictionary*</a><br />A collection. This value will not be `null`.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a><br />The count of the *dictionary*.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3">DictionaryMessagePackSerializerBase(TDictionary, TKey, TValue) Class</a><br /><a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers Namespace</a><br />