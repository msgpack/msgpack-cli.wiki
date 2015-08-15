# MessagePackObject.Inequality Operator 
 

Compare two instances are not equal.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	MessagePackObject left,
	MessagePackObject right
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	left As MessagePackObject,
	right As MessagePackObject
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim left As MessagePackObject
Dim right As MessagePackObject
Dim returnValue As Boolean

returnValue = (left <> right)
```

**C++**<br />
``` C++
public:
static bool operator !=(
	MessagePackObject left, 
	MessagePackObject right
)
```

**F#**<br />
``` F#
static let inline (<>)
        left : MessagePackObject * 
        right : MessagePackObject  : bool
```


#### Parameters
&nbsp;<dl><dt>left</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a><br /><a href="T_MsgPack_MessagePackObject">MessagePackObject</a> instance.</dd><dt>right</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a><br /><a href="T_MsgPack_MessagePackObject">MessagePackObject</a> instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />Whether value of *left* and *right* are not equal each other or are equal.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />