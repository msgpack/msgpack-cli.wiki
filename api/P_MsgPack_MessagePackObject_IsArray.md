# MessagePackObject.IsArray Property 
 

Get the value indicates whether this instance wraps list (array) or not.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool IsArray { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property IsArray As Boolean
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObject
Dim value As Boolean

value = instance.IsArray

```

**C++**<br />
``` C++
public:
property bool IsArray {
	bool get ();
}
```

**F#**<br />
``` F#
member IsArray : bool with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />This instance wraps list (array) then true.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />