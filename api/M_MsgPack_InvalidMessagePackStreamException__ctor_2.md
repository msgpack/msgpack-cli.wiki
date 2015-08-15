# InvalidMessagePackStreamException Constructor (String, Exception)
 

Initializes a new instance of the <a href="T_MsgPack_InvalidMessagePackStreamException">InvalidMessagePackStreamException</a> class with a specified error message and a reference to the inner exception that is the cause of this exception.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public InvalidMessagePackStreamException(
	string message,
	Exception inner
)
```

**VB**<br />
``` VB
Public Sub New ( 
	message As String,
	inner As Exception
)
```

**VB Usage**<br />
``` VB Usage
Dim message As String
Dim inner As Exception

Dim instance As New InvalidMessagePackStreamException(message, 
	inner)
```

**C++**<br />
``` C++
public:
InvalidMessagePackStreamException(
	String^ message, 
	Exception^ inner
)
```

**F#**<br />
``` F#
new : 
        message : string * 
        inner : Exception -> InvalidMessagePackStreamException
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">System.String</a><br />The error message that explains the reason for the exception.</dd><dt>inner</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">System.Exception</a><br />The exception that is the cause of the current exception, or a `null` if no inner exception is specified.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_InvalidMessagePackStreamException">InvalidMessagePackStreamException Class</a><br /><a href="Overload_MsgPack_InvalidMessagePackStreamException__ctor">InvalidMessagePackStreamException Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />