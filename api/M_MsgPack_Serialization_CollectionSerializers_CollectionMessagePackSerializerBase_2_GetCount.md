# CollectionMessagePackSerializerBase(*TCollection*, *TItem*).GetCount Method 
 

When overridden in derived class, returns count of the collection.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected abstract int GetCount(
	TCollection collection
)
```

**VB**<br />
``` VB
Protected MustOverride Function GetCount ( 
	collection As TCollection
) As Integer
```

**VB Usage**<br />
``` VB Usage
Dim collection As TCollection
Dim returnValue As Integer

returnValue = Me.GetCount(collection)
```

**C++**<br />
``` C++
protected:
virtual int GetCount(
	TCollection collection
) abstract
```

**F#**<br />
``` F#
abstract GetCount : 
        collection : 'TCollection -> int 

```


#### Parameters
&nbsp;<dl><dt>collection</dt><dd>Type: <a href="T_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializerBase_2">*TCollection*</a><br />A collection. This value will not be `null`.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a><br />The count of the *collection*.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializerBase_2">CollectionMessagePackSerializerBase(TCollection, TItem) Class</a><br /><a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers Namespace</a><br />