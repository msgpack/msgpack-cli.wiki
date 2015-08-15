# Packer.SeekTo Method 
 

When overridden by derived class, change current position to specified offset.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected virtual void SeekTo(
	long offset
)
```

**VB**<br />
``` VB
Protected Overridable Sub SeekTo ( 
	offset As Long
)
```

**VB Usage**<br />
``` VB Usage
Dim offset As Long

Me.SeekTo(offset)
```

**C++**<br />
``` C++
protected:
virtual void SeekTo(
	long long offset
)
```

**F#**<br />
``` F#
abstract SeekTo : 
        offset : int64 -> unit 
override SeekTo : 
        offset : int64 -> unit 
```


#### Parameters
&nbsp;<dl><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">System.Int64</a><br />Offset. You shoud not specify the value which causes underflow or overflow.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_self">NotSupportedException</a></td><td>A class of this instance does not support seek.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />