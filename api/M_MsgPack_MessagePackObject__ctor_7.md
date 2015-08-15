# MessagePackObject Constructor (IList(MessagePackObject))
 

Initializes a new instance wraps <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_self">IList(T)</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackObject(
	IList<MessagePackObject> value
)
```

**VB**<br />
``` VB
Public Sub New ( 
	value As IList(Of MessagePackObject)
)
```

**VB Usage**<br />
``` VB Usage
Dim value As IList(Of MessagePackObject)

Dim instance As New MessagePackObject(value)
```

**C++**<br />
``` C++
public:
MessagePackObject(
	IList<MessagePackObject>^ value
)
```

**F#**<br />
``` F#
new : 
        value : IList<MessagePackObject> -> MessagePackObject
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_self">System.Collections.Generic.IList</a>(<a href="T_MsgPack_MessagePackObject">MessagePackObject</a>)<br />The collection to be copied.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="Overload_MsgPack_MessagePackObject__ctor">MessagePackObject Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />