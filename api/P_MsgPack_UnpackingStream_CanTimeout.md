# UnpackingStream.CanTimeout Property 
 

Gets a value that determines whether the current stream can time out.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public override sealed bool CanTimeout { get; }
```

**VB**<br />
``` VB
Public Overrides NotOverridable ReadOnly Property CanTimeout As Boolean
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As UnpackingStream
Dim value As Boolean

value = instance.CanTimeout

```

**C++**<br />
``` C++
public:
virtual property bool CanTimeout {
	bool get () override sealed;
}
```

**F#**<br />
``` F#
abstract CanTimeout : bool with get
override CanTimeout : bool with get
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />A value that determines whether the current stream can time out.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_self">ObjectDisposedException</a></td><td>Methods were called after the stream was closed.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_UnpackingStream">UnpackingStream Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />