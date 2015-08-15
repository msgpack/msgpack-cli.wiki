# UnpackingStream.Length Property 
 

Gets the length in bytes of the stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public override sealed long Length { get; }
```

**VB**<br />
``` VB
Public Overrides NotOverridable ReadOnly Property Length As Long
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As UnpackingStream
Dim value As Long

value = instance.Length

```

**C++**<br />
``` C++
public:
virtual property long long Length {
	long long get () override sealed;
}
```

**F#**<br />
``` F#
abstract Length : int64 with get
override Length : int64 with get
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a><br />A long value representing the length of the raw binary length. This value must be between 0 and <a href="http://msdn2.microsoft.com/en-us/library/92chhbf3" target="_self">MaxValue</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_self">ObjectDisposedException</a></td><td>Methods were called after the stream was closed.</td></tr></table>

## Remarks
This property never throws <a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_self">NotSupportedException</a> even if CanSeek() is `false`.

## See Also


#### Reference
<a href="T_MsgPack_UnpackingStream">UnpackingStream Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />