# Packer.CanSeek Property 
 

Get whether this class supports seek operation and quering <a href="P_MsgPack_Packer_Position">Position</a> property.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public virtual bool CanSeek { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property CanSeek As Boolean
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim value As Boolean

value = instance.CanSeek

```

**C++**<br />
``` C++
public:
virtual property bool CanSeek {
	bool get ();
}
```

**F#**<br />
``` F#
abstract CanSeek : bool with get
override CanSeek : bool with get
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />If this class supports seek operation and quering <a href="P_MsgPack_Packer_Position">Position</a> property then true.

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />