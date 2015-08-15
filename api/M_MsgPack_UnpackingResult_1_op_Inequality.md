# UnpackingResult(*T*).Inequality Operator 
 

Compare two instances are not equal.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	UnpackingResult<T> left,
	UnpackingResult<T> right
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	left As UnpackingResult(Of T),
	right As UnpackingResult(Of T)
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim left As UnpackingResult(Of T)
Dim right As UnpackingResult(Of T)
Dim returnValue As Boolean

returnValue = (left <> right)
```

**C++**<br />
``` C++
public:
static bool operator !=(
	UnpackingResult<T> left, 
	UnpackingResult<T> right
)
```

**F#**<br />
``` F#
static let inline (<>)
        left : UnpackingResult<'T> * 
        right : UnpackingResult<'T>  : bool
```


#### Parameters
&nbsp;<dl><dt>left</dt><dd>Type: <a href="T_MsgPack_UnpackingResult_1">MsgPack.UnpackingResult</a>(<a href="T_MsgPack_UnpackingResult_1">*T*</a>)<br /><a href="T_MsgPack_UnpackingResult_1">UnpackingResult(T)</a> instance.</dd><dt>right</dt><dd>Type: <a href="T_MsgPack_UnpackingResult_1">MsgPack.UnpackingResult</a>(<a href="T_MsgPack_UnpackingResult_1">*T*</a>)<br /><a href="T_MsgPack_UnpackingResult_1">UnpackingResult(T)</a> instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />Whether value of *left* and *right* are not equal each other or are equal.

## See Also


#### Reference
<a href="T_MsgPack_UnpackingResult_1">UnpackingResult(T) Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />