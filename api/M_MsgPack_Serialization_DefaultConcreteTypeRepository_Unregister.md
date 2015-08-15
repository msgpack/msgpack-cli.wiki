# DefaultConcreteTypeRepository.Unregister Method 
 

Unregisters the default type of the collection.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool Unregister(
	Type abstractCollectionType
)
```

**VB**<br />
``` VB
Public Function Unregister ( 
	abstractCollectionType As Type
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As DefaultConcreteTypeRepository
Dim abstractCollectionType As Type
Dim returnValue As Boolean

returnValue = instance.Unregister(abstractCollectionType)
```

**C++**<br />
``` C++
public:
bool Unregister(
	Type^ abstractCollectionType
)
```

**F#**<br />
``` F#
member Unregister : 
        abstractCollectionType : Type -> bool 

```


#### Parameters
&nbsp;<dl><dt>abstractCollectionType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />Type of the abstract collection.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if default collection type is removed successfully; otherwise, `false`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_DefaultConcreteTypeRepository">DefaultConcreteTypeRepository Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />