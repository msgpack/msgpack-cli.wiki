# NonGenericEnumerableMessagePackSerializerBase(*TCollection*).AddItem Method 
 

When implemented by derive class, adds the deserialized item to the collection on *TCollection* specific manner to implement <a href="M_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1_UnpackToCore">UnpackToCore(Unpacker, TCollection)</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected virtual void AddItem(
	TCollection collection,
	Object item
)
```

**VB**<br />
``` VB
Protected Overridable Sub AddItem ( 
	collection As TCollection,
	item As Object
)
```

**VB Usage**<br />
``` VB Usage
Dim collection As TCollection
Dim item As Object

Me.AddItem(collection, item)
```

**C++**<br />
``` C++
protected:
virtual void AddItem(
	TCollection collection, 
	Object^ item
)
```

**F#**<br />
``` F#
abstract AddItem : 
        collection : 'TCollection * 
        item : Object -> unit 
override AddItem : 
        collection : 'TCollection * 
        item : Object -> unit 
```


#### Parameters
&nbsp;<dl><dt>collection</dt><dd>Type: <a href="T_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1">*TCollection*</a><br />The collection to be added.</dd><dt>item</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />The item to be added.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_self">NotSupportedException</a></td><td>This implementation always throws it.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1">NonGenericEnumerableMessagePackSerializerBase(TCollection) Class</a><br /><a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers Namespace</a><br />