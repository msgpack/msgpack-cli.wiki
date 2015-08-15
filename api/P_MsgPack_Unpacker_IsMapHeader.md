# Unpacker.IsMapHeader Property 
 

Gets a value indicating whether this instance is positioned to map header.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public abstract bool IsMapHeader { get; }
```

**VB**<br />
``` VB
Public MustOverride ReadOnly Property IsMapHeader As Boolean
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim value As Boolean

value = instance.IsMapHeader

```

**C++**<br />
``` C++
public:
virtual property bool IsMapHeader {
	bool get () abstract;
}
```

**F#**<br />
``` F#
abstract IsMapHeader : bool with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if this instance is positioned to map header; otherwise, `false`.

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />