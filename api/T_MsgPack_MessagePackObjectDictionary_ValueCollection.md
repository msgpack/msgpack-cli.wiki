# MessagePackObjectDictionary.ValueCollection Class
 

Represents the collection of values in a <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;MsgPack.MessagePackObjectDictionary.ValueCollection<br />
**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public sealed class ValueCollection : ICollection<MessagePackObject>, 
	IEnumerable<MessagePackObject>, ICollection, IEnumerable
```

**VB**<br />
``` VB
<SerializableAttribute>
Public NotInheritable Class ValueCollection
	Implements ICollection(Of MessagePackObject), IEnumerable(Of MessagePackObject), 
	ICollection, IEnumerable
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary.ValueCollection
```

**C++**<br />
``` C++
[SerializableAttribute]
public ref class ValueCollection sealed : ICollection<MessagePackObject>, 
	IEnumerable<MessagePackObject>, ICollection, IEnumerable
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<SerializableAttribute>]
type ValueCollection =  
    class
        interface ICollection<MessagePackObject>
        interface IEnumerable<MessagePackObject>
        interface ICollection
        interface IEnumerable
    end
```

The MessagePackObjectDictionary.ValueCollection type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_MessagePackObjectDictionary_ValueCollection_Count">Count</a></td><td>
Gets the number of elements contained in the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_self">ICollection(T)</a>.</td></tr></table>&nbsp;
<a href="#messagepackobjectdictionary.valuecollection-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_ValueCollection_CopyTo">CopyTo(MessagePackObject[])</a></td><td>
Copies the entire collection to a compatible one-dimensional array, starting at the beginning of the target array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_ValueCollection_CopyTo_1">CopyTo(MessagePackObject[], Int32)</a></td><td>
Copies the entire collection to a compatible one-dimensional array, starting at the specified index of the target array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_ValueCollection_CopyTo_2">CopyTo(Int32, MessagePackObject[], Int32, Int32)</a></td><td>
Copies a range of elements from this collection to a compatible one-dimensional array, starting at the specified index of the target array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_ValueCollection_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through this collction.</td></tr></table>&nbsp;
<a href="#messagepackobjectdictionary.valuecollection-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack">MsgPack Namespace</a><br />