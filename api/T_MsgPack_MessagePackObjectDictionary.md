# MessagePackObjectDictionary Class
 

Implements <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_self">IDictionary(TKey, TValue)</a> for <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;MsgPack.MessagePackObjectDictionary<br />
**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class MessagePackObjectDictionary : IDictionary<MessagePackObject, MessagePackObject>, 
	ICollection<KeyValuePair<MessagePackObject, MessagePackObject>>, IEnumerable<KeyValuePair<MessagePackObject, MessagePackObject>>, 
	IDictionary, ICollection, IEnumerable
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class MessagePackObjectDictionary
	Implements IDictionary(Of MessagePackObject, MessagePackObject), 
	ICollection(Of KeyValuePair(Of MessagePackObject, MessagePackObject)), IEnumerable(Of KeyValuePair(Of MessagePackObject, MessagePackObject)), 
	IDictionary, ICollection, IEnumerable
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary
```

**C++**<br />
``` C++
[SerializableAttribute]
public ref class MessagePackObjectDictionary : IDictionary<MessagePackObject, MessagePackObject>, 
	ICollection<KeyValuePair<MessagePackObject, MessagePackObject>>, IEnumerable<KeyValuePair<MessagePackObject, MessagePackObject>>, 
	IDictionary, ICollection, IEnumerable
```

**F#**<br />
``` F#
[<SerializableAttribute>]
type MessagePackObjectDictionary =  
    class
        interface IDictionary<MessagePackObject, MessagePackObject>
        interface ICollection<KeyValuePair<MessagePackObject, MessagePackObject>>
        interface IEnumerable<KeyValuePair<MessagePackObject, MessagePackObject>>
        interface IDictionary
        interface ICollection
        interface IEnumerable
    end
```

The MessagePackObjectDictionary type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary__ctor">MessagePackObjectDictionary()</a></td><td>
Initializes an empty new instance of the MessagePackObjectDictionary class with default capacity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary__ctor_2">MessagePackObjectDictionary(Int32)</a></td><td>
Initializes an empty new instance of the MessagePackObjectDictionary class with specified initial capacity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary__ctor_1">MessagePackObjectDictionary(IDictionary(MessagePackObject, MessagePackObject))</a></td><td>
Initializes a new instance of the MessagePackObjectDictionary class.</td></tr></table>&nbsp;
<a href="#messagepackobjectdictionary-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_MessagePackObjectDictionary_Count">Count</a></td><td>
Gets the number of elements contained in the MessagePackObjectDictionary.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_MessagePackObjectDictionary_IsFrozen">IsFrozen</a></td><td>
Gets a value indicating whether this instance is frozen.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_MessagePackObjectDictionary_Item">Item</a></td><td>
Gets or sets the element with the specified key.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_MessagePackObjectDictionary_Keys">Keys</a></td><td>
Gets an <a href="T_MsgPack_MessagePackObjectDictionary_KeySet">MessagePackObjectDictionary.KeySet</a> containing the keys of the MessagePackObjectDictionary.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_MessagePackObjectDictionary_Values">Values</a></td><td>
Gets an <a href="T_MsgPack_MessagePackObjectDictionary_ValueCollection">MessagePackObjectDictionary.ValueCollection</a> containing the values of the MessagePackObjectDictionary.</td></tr></table>&nbsp;
<a href="#messagepackobjectdictionary-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_Add">Add</a></td><td>
Adds the specified key and value to the dictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_AsFrozen">AsFrozen</a></td><td>
Gets a copy of this instance as frozen instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_Clear">Clear</a></td><td>
Removes all items from the MessagePackObjectDictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_ContainsKey">ContainsKey</a></td><td>
Determines whether the MessagePackObjectDictionary contains an element with the specified key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_ContainsValue">ContainsValue</a></td><td>
Determines whether the MessagePackObjectDictionary contains an element with the specified value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_Freeze">Freeze</a></td><td>
Freezes this instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the MessagePackObjectDictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_Remove">Remove</a></td><td>
Removes the element with the specified key from the MessagePackObjectDictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_TryGetValue">TryGetValue</a></td><td>
Gets the value associated with the specified key.</td></tr></table>&nbsp;
<a href="#messagepackobjectdictionary-class">Back to Top</a>

## Remarks
This dictionary handles <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> type semantics for the key. Additionally, this dictionary implements 'freezing' feature. For details, see <a href="P_MsgPack_MessagePackObjectDictionary_IsFrozen">IsFrozen</a>, <a href="M_MsgPack_MessagePackObjectDictionary_Freeze">Freeze()</a>, and <a href="M_MsgPack_MessagePackObjectDictionary_AsFrozen">AsFrozen()</a>.

## See Also


#### Reference
<a href="N_MsgPack">MsgPack Namespace</a><br />