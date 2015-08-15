# Packer.Position Property 
 

Get current position of underlying stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public virtual long Position { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property Position As Long
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim value As Long

value = instance.Position

```

**C++**<br />
``` C++
public:
virtual property long long Position {
	long long get ();
}
```

**F#**<br />
``` F#
abstract Position : int64 with get
override Position : int64 with get
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a><br />Opaque position value of underlying stream.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_self">NotSupportedException</a></td><td>A class of this instance does not support seek.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />