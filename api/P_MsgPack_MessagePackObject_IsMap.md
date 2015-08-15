# MessagePackObject.IsMap Property 
 

Get the value indicates whether this instance wraps dictionary (map) or not.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool IsMap { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property IsMap As Boolean
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObject
Dim value As Boolean

value = instance.IsMap

```

**C++**<br />
``` C++
public:
property bool IsMap {
	bool get ();
}
```

**F#**<br />
``` F#
member IsMap : bool with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />This instance wraps dictionary (map) then true.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />