# MessageTypeException Class
 

Represents unpacking error when message type is unknown or unavailable.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">System.Exception</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MsgPack.MessageTypeException<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MsgPack_UnassignedMessageTypeException">MsgPack.UnassignedMessageTypeException</a><br />
**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class MessageTypeException : Exception
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class MessageTypeException
	Inherits Exception
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessageTypeException
```

**C++**<br />
``` C++
[SerializableAttribute]
public ref class MessageTypeException : public Exception
```

**F#**<br />
``` F#
[<SerializableAttribute>]
type MessageTypeException =  
    class
        inherit Exception
    end
```


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessageTypeException__ctor">MessageTypeException()</a></td><td>
Initializes a new instance of the MessageTypeException class with the default error message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessageTypeException__ctor_2">MessageTypeException(String)</a></td><td>
Initializes a new instance of the MessageTypeException class with a specified error message.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MsgPack_MessageTypeException__ctor_1">MessageTypeException(SerializationInfo, StreamingContext)</a></td><td>
Initializes a new instance of the MessageTypeException class with serialized data.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_MessageTypeException__ctor_3">MessageTypeException(String, Exception)</a></td><td>
Initializes a new instance of the MessageTypeException class with a specified error message and a reference to the inner exception that is the cause of this exception.</td></tr></table>&nbsp;
<a href="#messagetypeexception-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack">MsgPack Namespace</a><br />