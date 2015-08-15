# MessageNotSupportedException Constructor (String, Exception)
 

Initializes a new instance of the <a href="T_MsgPack_MessageNotSupportedException">MessageNotSupportedException</a> class with a specified error message and a reference to the inner exception that is the cause of this exception.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessageNotSupportedException(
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

Dim instance As New MessageNotSupportedException(message, 
	inner)
```

**C++**<br />
``` C++
public:
MessageNotSupportedException(
	String^ message, 
	Exception^ inner
)
```

**F#**<br />
``` F#
new : 
        message : string * 
        inner : Exception -> MessageNotSupportedException
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">System.String</a><br />The error message that explains the reason for the exception.</dd><dt>inner</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">System.Exception</a><br />The exception that is the cause of the current exception, or a `null` if no inner exception is specified.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_MessageNotSupportedException">MessageNotSupportedException Class</a><br /><a href="Overload_MsgPack_MessageNotSupportedException__ctor">MessageNotSupportedException Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />