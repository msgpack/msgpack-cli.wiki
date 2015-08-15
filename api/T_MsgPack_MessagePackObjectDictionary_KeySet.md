# MessagePackObjectDictionary.KeySet Class
 

Represents the set of <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a> keys.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;MsgPack.MessagePackObjectDictionary.KeySet<br />
**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public sealed class KeySet : ISet<MessagePackObject>, 
	ICollection<MessagePackObject>, IEnumerable<MessagePackObject>, ICollection, 
	IEnumerable
```

**VB**<br />
``` VB
<SerializableAttribute>
Public NotInheritable Class KeySet
	Implements ISet(Of MessagePackObject), ICollection(Of MessagePackObject), 
	IEnumerable(Of MessagePackObject), ICollection, IEnumerable
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary.KeySet
```

**C++**<br />
``` C++
[SerializableAttribute]
public ref class KeySet sealed : ISet<MessagePackObject>, 
	ICollection<MessagePackObject>, IEnumerable<MessagePackObject>, ICollection, 
	IEnumerable
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<SerializableAttribute>]
type KeySet =  
    class
        interface ISet<MessagePackObject>
        interface ICollection<MessagePackObject>
        interface IEnumerable<MessagePackObject>
        interface ICollection
        interface IEnumerable
    end
```

The MessagePackObjectDictionary.KeySet type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_MessagePackObjectDictionary_KeySet_Count">Count</a></td><td>
Gets the number of elements contained in the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_self">ICollection(T)</a>.</td></tr></table>&nbsp;
<a href="#messagepackobjectdictionary.keyset-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_KeySet_CopyTo">CopyTo(MessagePackObject[])</a></td><td>
Copies the entire collection to a compatible one-dimensional array, starting at the beginning of the target array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_KeySet_CopyTo_1">CopyTo(MessagePackObject[], Int32)</a></td><td>
Copies the entire collection to a compatible one-dimensional array, starting at the specified index of the target array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_KeySet_CopyTo_2">CopyTo(Int32, MessagePackObject[], Int32, Int32)</a></td><td>
Copies a range of elements from this collection to a compatible one-dimensional array, starting at the specified index of the target array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_KeySet_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through this collction.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_KeySet_IsProperSubsetOf">IsProperSubsetOf</a></td><td>
Determines whether this set is proper subset of the specified collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_KeySet_IsProperSupersetOf">IsProperSupersetOf</a></td><td>
Determines whether this set is proper superset of the specified collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_KeySet_IsSubsetOf">IsSubsetOf</a></td><td>
Determines whether this set is subset of the specified collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_KeySet_IsSupersetOf">IsSupersetOf</a></td><td>
Determines whether this set is superset of the specified collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_KeySet_Overlaps">Overlaps</a></td><td>
Determines whether the current set and a specified collection share common elements.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_KeySet_SetEquals">SetEquals</a></td><td>
Determines whether this set and the specified collection contain the same elements.</td></tr></table>&nbsp;
<a href="#messagepackobjectdictionary.keyset-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack">MsgPack Namespace</a><br />