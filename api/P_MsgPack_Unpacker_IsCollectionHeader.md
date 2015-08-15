# Unpacker.IsCollectionHeader Property 
 

Gets a value indicating whether this instance is positioned to array or map header.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public virtual bool IsCollectionHeader { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property IsCollectionHeader As Boolean
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim value As Boolean

value = instance.IsCollectionHeader

```

**C++**<br />
``` C++
public:
virtual property bool IsCollectionHeader {
	bool get ();
}
```

**F#**<br />
``` F#
abstract IsCollectionHeader : bool with get
override IsCollectionHeader : bool with get
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true` if this instance is positioned to array or map header; otherwise, `false`.

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />