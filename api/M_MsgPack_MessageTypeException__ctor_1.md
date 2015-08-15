# MessageTypeException Constructor (SerializationInfo, StreamingContext)
 

Initializes a new instance of the <a href="T_MsgPack_MessageTypeException">MessageTypeException</a> class with serialized data.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected MessageTypeException(
	SerializationInfo info,
	StreamingContext context
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	info As SerializationInfo,
	context As StreamingContext
)
```

**VB Usage**<br />
``` VB Usage
Dim info As SerializationInfo
Dim context As StreamingContext

Dim instance As New MessageTypeException(info, context)
```

**C++**<br />
``` C++
protected:
MessageTypeException(
	SerializationInfo^ info, 
	StreamingContext context
)
```

**F#**<br />
``` F#
new : 
        info : SerializationInfo * 
        context : StreamingContext -> MessageTypeException
```


#### Parameters
&nbsp;<dl><dt>info</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_self">System.Runtime.Serialization.SerializationInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_self">SerializationInfo</a> that holds the serialized object data about the exception being thrown.</dd><dt>context</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_self">System.Runtime.Serialization.StreamingContext</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_self">StreamingContext</a> that contains contextual information about the source or destination.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>The *info* parameter is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>The class name is `null` or [P:HResult] is zero (0).</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_MessageTypeException">MessageTypeException Class</a><br /><a href="Overload_MsgPack_MessageTypeException__ctor">MessageTypeException Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />