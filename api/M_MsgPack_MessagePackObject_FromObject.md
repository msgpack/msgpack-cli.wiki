# MessagePackObject.FromObject Method 
 

Wraps specified object as <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> recursively.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static MessagePackObject FromObject(
	Object boxedValue
)
```

**VB**<br />
``` VB
Public Shared Function FromObject ( 
	boxedValue As Object
) As MessagePackObject
```

**VB Usage**<br />
``` VB Usage
Dim boxedValue As Object
Dim returnValue As MessagePackObject

returnValue = MessagePackObject.FromObject(boxedValue)
```

**C++**<br />
``` C++
public:
static MessagePackObject FromObject(
	Object^ boxedValue
)
```

**F#**<br />
``` F#
static member FromObject : 
        boxedValue : Object -> MessagePackObject 

```


#### Parameters
&nbsp;<dl><dt>boxedValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />Object to be wrapped.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_MessagePackObject">MessagePackObject</a><br /><a href="T_MsgPack_MessagePackObject">MessagePackObject</a> wrapps *boxedValue*.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>*boxedValue* is not primitive value type, list of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>, dictionary of <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>[], or null.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />