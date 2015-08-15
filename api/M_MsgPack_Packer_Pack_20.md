# Packer.Pack Method (UInt32)
 

Packs <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_self">UInt32</a> value to current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[CLSCompliantAttribute(false)]
public Packer Pack(
	uint value
)
```

**VB**<br />
``` VB
<CLSCompliantAttribute(false)>
Public Function Pack ( 
	value As UInteger
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim value As UInteger
Dim returnValue As Packer

returnValue = instance.Pack(value)
```

**C++**<br />
``` C++
public:
[CLSCompliantAttribute(false)]
Packer^ Pack(
	unsigned int value
)
```

**F#**<br />
``` F#
[<CLSCompliantAttribute(false)>]
member Pack : 
        value : uint32 -> Packer 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_self">System.UInt32</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_self">UInt32</a> value.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />This instance.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_self">ObjectDisposedException</a></td><td>This instance has been disposed.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_Pack">Pack Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />