# MessagePackObjectDictionary.IsFrozen Property 
 

Gets a value indicating whether this instance is frozen.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool IsFrozen { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property IsFrozen As Boolean
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary
Dim value As Boolean

value = instance.IsFrozen

```

**C++**<br />
``` C++
public:
property bool IsFrozen {
	bool get ();
}
```

**F#**<br />
``` F#
member IsFrozen : bool with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if this instance is frozen; otherwise, `false`.

## Remarks
This operation is an O(1) operation.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />