# UnpackingStream.CanWrite Property 
 

Gets a value indicating whether the current stream supports writing.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public override sealed bool CanWrite { get; }
```

**VB**<br />
``` VB
Public Overrides NotOverridable ReadOnly Property CanWrite As Boolean
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As UnpackingStream
Dim value As Boolean

value = instance.CanWrite

```

**C++**<br />
``` C++
public:
virtual property bool CanWrite {
	bool get () override sealed;
}
```

**F#**<br />
``` F#
abstract CanWrite : bool with get
override CanWrite : bool with get
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />Always `false`.

## See Also


#### Reference
<a href="T_MsgPack_UnpackingStream">UnpackingStream Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />