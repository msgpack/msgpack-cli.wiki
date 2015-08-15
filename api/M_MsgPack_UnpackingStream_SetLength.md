# UnpackingStream.SetLength Method 
 

Throws <a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_self">NotSupportedException</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public override sealed void SetLength(
	long value
)
```

**VB**<br />
``` VB
Public Overrides NotOverridable Sub SetLength ( 
	value As Long
)
```

**VB Usage**<br />
``` VB Usage
Dim instance As UnpackingStream
Dim value As Long

instance.SetLength(value)
```

**C++**<br />
``` C++
public:
virtual void SetLength(
	long long value
) override sealed
```

**F#**<br />
``` F#
abstract SetLength : 
        value : int64 -> unit 
override SetLength : 
        value : int64 -> unit 
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">System.Int64</a><br />Never used.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_self">NotSupportedException</a></td><td>Always thrown.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_UnpackingStream">UnpackingStream Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />