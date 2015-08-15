# MessagePackObject.IsNil Property 
 

Get whether this instance represents nil.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool IsNil { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property IsNil As Boolean
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObject
Dim value As Boolean

value = instance.IsNil

```

**C++**<br />
``` C++
public:
property bool IsNil {
	bool get ();
}
```

**F#**<br />
``` F#
member IsNil : bool with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />If this instance represents nil object, then true.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />