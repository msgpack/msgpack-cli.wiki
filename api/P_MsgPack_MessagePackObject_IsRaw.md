# MessagePackObject.IsRaw Property 
 

Get the value indicates whether this instance wraps raw binary (or string) or not.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool IsRaw { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property IsRaw As Boolean
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObject
Dim value As Boolean

value = instance.IsRaw

```

**C++**<br />
``` C++
public:
property bool IsRaw {
	bool get ();
}
```

**F#**<br />
``` F#
member IsRaw : bool with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />This instance wraps raw binary (or string) then true.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />