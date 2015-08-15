# MessagePackObjectDictionary.Enumerator Structure
 

Enumerates the elements of a <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a> in order.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public struct Enumerator : IEnumerator<KeyValuePair<MessagePackObject, MessagePackObject>>, 
	IDisposable, IDictionaryEnumerator, IEnumerator
```

**VB**<br />
``` VB
Public Structure Enumerator
	Implements IEnumerator(Of KeyValuePair(Of MessagePackObject, MessagePackObject)), 
	IDisposable, IDictionaryEnumerator, IEnumerator
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary.Enumerator
```

**C++**<br />
``` C++
public value class Enumerator : IEnumerator<KeyValuePair<MessagePackObject, MessagePackObject>>, 
	IDisposable, IDictionaryEnumerator, IEnumerator
```

**F#**<br />
``` F#
[<SealedAttribute>]
type Enumerator =  
    struct
        interface IEnumerator<KeyValuePair<MessagePackObject, MessagePackObject>>
        interface IDisposable
        interface IDictionaryEnumerator
        interface IEnumerator
    end
```

The MessagePackObjectDictionary.Enumerator type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_MessagePackObjectDictionary_Enumerator_Current">Current</a></td><td>
Gets the element at the current position of the enumerator.</td></tr></table>&nbsp;
<a href="#messagepackobjectdictionary.enumerator-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_Enumerator_Dispose">Dispose</a></td><td>
Releases all resources used by the this instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectDictionary_Enumerator_MoveNext">MoveNext</a></td><td>
Advances the enumerator to the next element of the underlying collection.</td></tr></table>&nbsp;
<a href="#messagepackobjectdictionary.enumerator-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack">MsgPack Namespace</a><br />