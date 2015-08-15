# DictionaryMessagePackSerializerBase(*TDictionary*, *TKey*, *TValue*).PackToCore Method 
 

Serializes specified object with specified <a href="T_MsgPack_Packer">Packer</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected override sealed void PackToCore(
	Packer packer,
	TDictionary objectTree
)
```

**VB**<br />
``` VB
Protected Overrides NotOverridable Sub PackToCore ( 
	packer As Packer,
	objectTree As TDictionary
)
```

**VB Usage**<br />
``` VB Usage
Dim packer As Packer
Dim objectTree As TDictionary

Me.PackToCore(packer, objectTree)
```

**C++**<br />
``` C++
protected:
virtual void PackToCore(
	Packer^ packer, 
	TDictionary objectTree
) override sealed
```

**F#**<br />
``` F#
abstract PackToCore : 
        packer : Packer * 
        objectTree : 'TDictionary -> unit 
override PackToCore : 
        packer : Packer * 
        objectTree : 'TDictionary -> unit 
```


#### Parameters
&nbsp;<dl><dt>packer</dt><dd>Type: <a href="T_MsgPack_Packer">MsgPack.Packer</a><br /><a href="T_MsgPack_Packer">Packer</a> which packs values in *objectTree*. This value will not be `null`.</dd><dt>objectTree</dt><dd>Type: <a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3">*TDictionary*</a><br />Object to be serialized.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>*TDictionary* is not serializable etc.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_CollectionSerializers_DictionaryMessagePackSerializerBase_3">DictionaryMessagePackSerializerBase(TDictionary, TKey, TValue) Class</a><br /><a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers Namespace</a><br />