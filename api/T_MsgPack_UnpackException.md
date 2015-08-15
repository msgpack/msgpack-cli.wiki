# UnpackException Class
 

Represents generic unpacking error.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">System.Exception</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MsgPack.UnpackException<br />
**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public sealed class UnpackException : Exception
```

**VB**<br />
``` VB
<SerializableAttribute>
Public NotInheritable Class UnpackException
	Inherits Exception
```

**VB Usage**<br />
``` VB Usage
Dim instance As UnpackException
```

**C++**<br />
``` C++
[SerializableAttribute]
public ref class UnpackException sealed : public Exception
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<SerializableAttribute>]
type UnpackException =  
    class
        inherit Exception
    end
```


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_UnpackException__ctor">UnpackException()</a></td><td>
Initializes a new instance of the UnpackException class with the default error message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_UnpackException__ctor_1">UnpackException(String)</a></td><td>
Initializes a new instance of the UnpackException class with a specified error message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_UnpackException__ctor_2">UnpackException(String, Exception)</a></td><td>
Initializes a new instance of the UnpackException class with a specified error message and a reference to the inner exception that is the cause of this exception.</td></tr></table>&nbsp;
<a href="#unpackexception-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack">MsgPack Namespace</a><br />