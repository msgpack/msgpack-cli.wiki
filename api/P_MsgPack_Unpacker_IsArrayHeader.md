# Unpacker.IsArrayHeader Property 
 

Gets a value indicating whether this instance is positioned to array header.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public abstract bool IsArrayHeader { get; }
```

**VB**<br />
``` VB
Public MustOverride ReadOnly Property IsArrayHeader As Boolean
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim value As Boolean

value = instance.IsArrayHeader

```

**C++**<br />
``` C++
public:
virtual property bool IsArrayHeader {
	bool get () abstract;
}
```

**F#**<br />
``` F#
abstract IsArrayHeader : bool with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if this instance is positioned to array header; otherwise, `false`.

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />