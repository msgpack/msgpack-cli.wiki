# Unpacker.UnderlyingStream Property 
 

Gets the underlying stream to handle direct API.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected virtual Stream UnderlyingStream { get; }
```

**VB**<br />
``` VB
Protected Overridable ReadOnly Property UnderlyingStream As Stream
	Get
```

**VB Usage**<br />
``` VB Usage
Dim value As Stream

value = Me.UnderlyingStream

```

**C++**<br />
``` C++
protected:
virtual property Stream^ UnderlyingStream {
	Stream^ get ();
}
```

**F#**<br />
``` F#
abstract UnderlyingStream : Stream with get
override UnderlyingStream : Stream with get
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a><br />\[Missing <value> documentation for "P:MsgPack.Unpacker.UnderlyingStream"\]

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_self">NotSupportedException</a></td><td>This instance does not supoort direct API.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />