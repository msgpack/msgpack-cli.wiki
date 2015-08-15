# MessagePackExtendedTypeObject.Inequality Operator 
 

Determines whether the specified <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a>s are not equal.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	MessagePackExtendedTypeObject left,
	MessagePackExtendedTypeObject right
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	left As MessagePackExtendedTypeObject,
	right As MessagePackExtendedTypeObject
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim left As MessagePackExtendedTypeObject
Dim right As MessagePackExtendedTypeObject
Dim returnValue As Boolean

returnValue = (left <> right)
```

**C++**<br />
``` C++
public:
static bool operator !=(
	MessagePackExtendedTypeObject left, 
	MessagePackExtendedTypeObject right
)
```

**F#**<br />
``` F#
static let inline (<>)
        left : MessagePackExtendedTypeObject * 
        right : MessagePackExtendedTypeObject  : bool
```


#### Parameters
&nbsp;<dl><dt>left</dt><dd>Type: <a href="T_MsgPack_MessagePackExtendedTypeObject">MsgPack.MessagePackExtendedTypeObject</a><br />A <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a>.</dd><dt>right</dt><dd>Type: <a href="T_MsgPack_MessagePackExtendedTypeObject">MsgPack.MessagePackExtendedTypeObject</a><br />A <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if the specified <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a>s are not equal; otherwise, `false`.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />