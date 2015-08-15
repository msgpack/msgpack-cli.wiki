# DefaultConcreteTypeRepository.Get Method 
 

Gets the default type for the collection.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Type Get(
	Type abstractCollectionType
)
```

**VB**<br />
``` VB
Public Function Get ( 
	abstractCollectionType As Type
) As Type
```

**VB Usage**<br />
``` VB Usage
Dim instance As DefaultConcreteTypeRepository
Dim abstractCollectionType As Type
Dim returnValue As Type

returnValue = instance.Get(abstractCollectionType)
```

**C++**<br />
``` C++
public:
Type^ Get(
	Type^ abstractCollectionType
)
```

**F#**<br />
``` F#
member Get : 
        abstractCollectionType : Type -> Type 

```


#### Parameters
&nbsp;<dl><dt>abstractCollectionType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />Type of the abstract collection.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">Type</a><br />Type of default concrete collection. If concrete collection type of *abstractCollectionType*, then returns `null`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*abstractCollectionType* is `null`.</td></tr></table>

## Remarks
By default, following types are registered:
&nbsp;<table><tr><th>Abstract Collection Type</th><th>Concrete Default Collection Type</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_self">IEnumerable(T)</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_self">List(T)</a></td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_self">ICollection(T)</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_self">List(T)</a></td></tr><tr><td>`ISet{T}` (.NET 4 or lator)</td><td><a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_self">HashSet(T)</a></td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_self">IList(T)</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_self">List(T)</a></td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_self">IDictionary(TKey, TValue)</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_self">Dictionary(TKey, TValue)</a></td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_self">IEnumerable</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_self">List(T)</a> of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/b1ht6113" target="_self">ICollection</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_self">List(T)</a> of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/30ft6hw7" target="_self">IList</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_self">List(T)</a> of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/9dhwsays" target="_self">IDictionary</a></td><td><a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a></td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_DefaultConcreteTypeRepository">DefaultConcreteTypeRepository Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />