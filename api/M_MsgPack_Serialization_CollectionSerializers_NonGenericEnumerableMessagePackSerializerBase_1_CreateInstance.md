# NonGenericEnumerableMessagePackSerializerBase(*TCollection*).CreateInstance Method 
 

Creates a new collection instance with specified initial capacity.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected abstract TCollection CreateInstance(
	int initialCapacity
)
```

**VB**<br />
``` VB
Protected MustOverride Function CreateInstance ( 
	initialCapacity As Integer
) As TCollection
```

**VB Usage**<br />
``` VB Usage
Dim initialCapacity As Integer
Dim returnValue As TCollection

returnValue = Me.CreateInstance(initialCapacity)
```

**C++**<br />
``` C++
protected:
virtual TCollection CreateInstance(
	int initialCapacity
) abstract
```

**F#**<br />
``` F#
abstract CreateInstance : 
        initialCapacity : int -> 'TCollection 

```


#### Parameters
&nbsp;<dl><dt>initialCapacity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />The initial capacy of creating collection. Note that this parameter may `0` for non-empty collection.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1">*TCollection*</a><br />New collection instance. This value will not be `null`.

## Remarks
An author of <a href="T_MsgPack_Unpacker">Unpacker</a> could implement unpacker for non-MessagePack format, so implementer of this interface should not rely on that *initialCapacity* reflects actual items count. For example, JSON unpacker cannot supply collection items count efficiently.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1">NonGenericEnumerableMessagePackSerializerBase(TCollection) Class</a><br /><a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers Namespace</a><br /><a href="M_MsgPack_Serialization_CollectionSerializers_ICollectionInstanceFactory_CreateInstance">ICollectionInstanceFactory.CreateInstance(Int32)</a><br />