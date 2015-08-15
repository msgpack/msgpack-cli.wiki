# DefaultConcreteTypeRepository.Register Method 
 

Registers the default type of the collection.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public void Register(
	Type abstractCollectionType,
	Type defaultCollectionType
)
```

**VB**<br />
``` VB
Public Sub Register ( 
	abstractCollectionType As Type,
	defaultCollectionType As Type
)
```

**VB Usage**<br />
``` VB Usage
Dim instance As DefaultConcreteTypeRepository
Dim abstractCollectionType As Type
Dim defaultCollectionType As Type

instance.Register(abstractCollectionType, 
	defaultCollectionType)
```

**C++**<br />
``` C++
public:
void Register(
	Type^ abstractCollectionType, 
	Type^ defaultCollectionType
)
```

**F#**<br />
``` F#
member Register : 
        abstractCollectionType : Type * 
        defaultCollectionType : Type -> unit 

```


#### Parameters
&nbsp;<dl><dt>abstractCollectionType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />Type of the abstract collection.</dd><dt>defaultCollectionType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />Default concrete type of the *abstractCollectionType*.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*abstractCollectionType* is `null`. Or *defaultCollectionType* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>*abstractCollectionType* is not collection type. Or *defaultCollectionType* is abstract class or interface. Or *defaultCollectionType* is open generic type but *abstractCollectionType* is closed generic type. Or *defaultCollectionType* is closed generic type but *abstractCollectionType* is open generic type. Or *defaultCollectionType* does not have same arity for *abstractCollectionType*. Or *defaultCollectionType* is not assignable to *abstractCollectionType* or the constructed type from *defaultCollectionType* will not be assignable to the constructed type from *abstractCollectionType*.</td></tr></table>

## Remarks
If you want to overwrite default type for collection interfaces, you can use this method. Note that this method only supports collection interface, that is subtype of the <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_self">IEnumerable</a> interface.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>If you register invalid type for *defaultCollectionType*, then runtime exception will be occurred. For example, you register <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_self">IEnumerable(T)</a> of <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_self">Char</a> and <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a> pair, but it will cause runtime error.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_DefaultConcreteTypeRepository">DefaultConcreteTypeRepository Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br /><a href="M_MsgPack_Serialization_DefaultConcreteTypeRepository_Get">DefaultConcreteTypeRepository.Get(Type)</a><br />