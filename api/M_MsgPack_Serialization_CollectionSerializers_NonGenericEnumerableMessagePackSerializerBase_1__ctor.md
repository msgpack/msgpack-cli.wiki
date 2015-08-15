# NonGenericEnumerableMessagePackSerializerBase(*TCollection*) Constructor 
 

Initializes a new instance of the <a href="T_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1">NonGenericEnumerableMessagePackSerializerBase(TCollection)</a> class.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected NonGenericEnumerableMessagePackSerializerBase(
	SerializationContext ownerContext,
	PolymorphismSchema schema
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	ownerContext As SerializationContext,
	schema As PolymorphismSchema
)
```

**VB Usage**<br />
``` VB Usage
Dim ownerContext As SerializationContext
Dim schema As PolymorphismSchema

Dim instance As New NonGenericEnumerableMessagePackSerializerBase(ownerContext, 
	schema)
```

**C++**<br />
``` C++
protected:
NonGenericEnumerableMessagePackSerializerBase(
	SerializationContext^ ownerContext, 
	PolymorphismSchema^ schema
)
```

**F#**<br />
``` F#
new : 
        ownerContext : SerializationContext * 
        schema : PolymorphismSchema -> NonGenericEnumerableMessagePackSerializerBase
```


#### Parameters
&nbsp;<dl><dt>ownerContext</dt><dd>Type: <a href="T_MsgPack_Serialization_SerializationContext">MsgPack.Serialization.SerializationContext</a><br />A <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which owns this serializer.</dd><dt>schema</dt><dd>Type: <a href="T_MsgPack_Serialization_PolymorphismSchema">MsgPack.Serialization.PolymorphismSchema</a><br />The schema for collection itself or its items for the member this instance will be used to. `null` will be considered as Default.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*ownerContext* is `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_CollectionSerializers_NonGenericEnumerableMessagePackSerializerBase_1">NonGenericEnumerableMessagePackSerializerBase(TCollection) Class</a><br /><a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers Namespace</a><br />