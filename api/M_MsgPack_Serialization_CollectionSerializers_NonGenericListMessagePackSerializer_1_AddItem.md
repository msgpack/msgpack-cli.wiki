# NonGenericListMessagePackSerializer(*TList*).AddItem Method 
 

Adds the deserialized item to the collection on *TList* specific manner to implement <a href="M_MsgPack_Serialization_MessagePackSerializer_1_UnpackToCore">UnpackToCore(Unpacker, T)</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected override void AddItem(
	TList collection,
	Object item
)
```

**VB**<br />
``` VB
Protected Overrides Sub AddItem ( 
	collection As TList,
	item As Object
)
```

**VB Usage**<br />
``` VB Usage
Dim collection As TList
Dim item As Object

Me.AddItem(collection, item)
```

**C++**<br />
``` C++
protected:
virtual void AddItem(
	TList collection, 
	Object^ item
) override
```

**F#**<br />
``` F#
abstract AddItem : 
        collection : 'TList * 
        item : Object -> unit 
override AddItem : 
        collection : 'TList * 
        item : Object -> unit 
```


#### Parameters
&nbsp;<dl><dt>collection</dt><dd>Type: <a href="T_MsgPack_Serialization_CollectionSerializers_NonGenericListMessagePackSerializer_1">*TList*</a><br />The collection to be added.</dd><dt>item</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />The item to be added.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_CollectionSerializers_NonGenericListMessagePackSerializer_1">NonGenericListMessagePackSerializer(TList) Class</a><br /><a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers Namespace</a><br />