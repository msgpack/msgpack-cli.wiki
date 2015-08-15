# ICollectionInstanceFactory Interface
 

Defines common interface for serializers which can genereate new empty instance.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public interface ICollectionInstanceFactory
```

**VB**<br />
``` VB
Public Interface ICollectionInstanceFactory
```

**VB Usage**<br />
``` VB Usage
Dim instance As ICollectionInstanceFactory
```

**C++**<br />
``` C++
public interface class ICollectionInstanceFactory
```

**F#**<br />
``` F#
type ICollectionInstanceFactory =  interface end
```

The ICollectionInstanceFactory type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_Serialization_CollectionSerializers_ICollectionInstanceFactory_CreateInstance">CreateInstance</a></td><td>
Creates a new collection instance with specified initial capacity.</td></tr></table>&nbsp;
<a href="#icollectioninstancefactory-interface">Back to Top</a>

## Remarks
All custom manually implemented or automatically generated serializers which treat collection (that is, they return objects implementing <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_self">IEnumerable</a> except few exceptions like <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a>).

## See Also


#### Reference
<a href="N_MsgPack_Serialization_CollectionSerializers">MsgPack.Serialization.CollectionSerializers Namespace</a><br />