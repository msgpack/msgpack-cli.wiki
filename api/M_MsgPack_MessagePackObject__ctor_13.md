# MessagePackObject Constructor (SByte)
 

Initializes a new instance of the <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> type which wraps <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">SByte</a> instance.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[CLSCompliantAttribute(false)]
public MessagePackObject(
	sbyte value
)
```

**VB**<br />
``` VB
<CLSCompliantAttribute(false)>
Public Sub New ( 
	value As SByte
)
```

**VB Usage**<br />
``` VB Usage
Dim value As SByte

Dim instance As New MessagePackObject(value)
```

**C++**<br />
``` C++
public:
[CLSCompliantAttribute(false)]
MessagePackObject(
	signed char value
)
```

**F#**<br />
``` F#
[<CLSCompliantAttribute(false)>]
new : 
        value : sbyte -> MessagePackObject
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">System.SByte</a><br />A <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> value to be wrapped.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="Overload_MsgPack_MessagePackObject__ctor">MessagePackObject Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />