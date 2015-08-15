# Packer.TryPackTinyUnsignedInteger Method 
 

Try packs <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> value to current stream as tiny fix num.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[CLSCompliantAttribute(false)]
protected bool TryPackTinyUnsignedInteger(
	ulong value
)
```

**VB**<br />
``` VB
<CLSCompliantAttribute(false)>
Protected Function TryPackTinyUnsignedInteger ( 
	value As ULong
) As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim value As ULong
Dim returnValue As Boolean

returnValue = Me.TryPackTinyUnsignedInteger(value)
```

**C++**<br />
``` C++
protected:
[CLSCompliantAttribute(false)]
bool TryPackTinyUnsignedInteger(
	unsigned long long value
)
```

**F#**<br />
``` F#
[<CLSCompliantAttribute(false)>]
member TryPackTinyUnsignedInteger : 
        value : uint64 -> bool 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_self">System.UInt64</a><br />Maybe tiny <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />If *value* has be packed successfully then true, otherwise false (normally, larger type required).

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />