# MessagePackObjectEqualityComparer Class
 

Implements <a href="http://msdn2.microsoft.com/en-us/library/ms132123" target="_self">EqualityComparer(T)</a> of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;MsgPack.MessagePackObjectEqualityComparer<br />
**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public sealed class MessagePackObjectEqualityComparer : IEqualityComparer<MessagePackObject>
```

**VB**<br />
``` VB
<SerializableAttribute>
Public NotInheritable Class MessagePackObjectEqualityComparer
	Implements IEqualityComparer(Of MessagePackObject)
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectEqualityComparer
```

**C++**<br />
``` C++
[SerializableAttribute]
public ref class MessagePackObjectEqualityComparer sealed : IEqualityComparer<MessagePackObject>
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<SerializableAttribute>]
type MessagePackObjectEqualityComparer =  
    class
        interface IEqualityComparer<MessagePackObject>
    end
```

The MessagePackObjectEqualityComparer type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectEqualityComparer__ctor">MessagePackObjectEqualityComparer</a></td><td>
Initializes a new instance of the MessagePackObjectEqualityComparer class.</td></tr></table>&nbsp;
<a href="#messagepackobjectequalitycomparer-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectEqualityComparer_Equals">Equals</a></td><td>
Determines whether two objects of type <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> are equal.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessagePackObjectEqualityComparer_GetHashCode">GetHashCode</a></td><td>
Returns a hash code for the specified <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>.</td></tr></table>&nbsp;
<a href="#messagepackobjectequalitycomparer-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack">MsgPack Namespace</a><br />