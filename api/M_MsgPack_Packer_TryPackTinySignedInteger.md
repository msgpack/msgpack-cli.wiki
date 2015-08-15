# Packer.TryPackTinySignedInteger Method 
 

Try packs <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">SByte</a> value to current stream as tiny fix num.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected bool TryPackTinySignedInteger(
	long value
)
```

**VB**<br />
``` VB
Protected Function TryPackTinySignedInteger ( 
	value As Long
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim value As Long
Dim returnValue As Boolean

returnValue = Me.TryPackTinySignedInteger(value)
```

**C++**<br />
``` C++
protected:
bool TryPackTinySignedInteger(
	long long value
)
```

**F#**<br />
``` F#
member TryPackTinySignedInteger : 
        value : int64 -> bool 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">System.Int64</a><br />Maybe tiny <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_self">SByte</a> value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />If *value* has be packed successfully then true, otherwise false (normally, larger type required).

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />