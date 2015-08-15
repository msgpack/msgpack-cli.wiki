# CollectionMessagePackSerializer(*TCollection*, *TItem*).AddItem Method 
 

Adds the deserialized item to the collection on *TCollection* specific manner to implement <a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackToCore">UnpackToCore(Unpacker, T)</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected override void AddItem(
	TCollection collection,
	TItem item
)
```

**VB**<br />
``` VB
Protected Overrides Sub AddItem ( 
	collection As TCollection,
	item As TItem
)
```

**VB Usage**<br />
``` VB Usage
Dim collection As TCollection
Dim item As TItem

Me.AddItem(collection, item)
```

**C++**<br />
``` C++
protected:
virtual void AddItem(
	TCollection collection, 
	TItem item
) override
```

**F#**<br />
``` F#
abstract AddItem : 
        collection : 'TCollection * 
        item : 'TItem -> unit 
override AddItem : 
        collection : 'TCollection * 
        item : 'TItem -> unit 
```


#### Parameters
&nbsp;<dl><dt>collection</dt><dd>Type: <a href="T_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializer_2">*TCollection*</a><br />The collection to be added.</dd><dt>item</dt><dd>Type: <a href="T_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializer_2">*TItem*</a><br />The item to be added.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_CollectionSerializers_CollectionMessagePackSerializer_2">CollectionMessagePackSerializer(TCollection, TItem) Class</a><br /><a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers Namespace</a><br />