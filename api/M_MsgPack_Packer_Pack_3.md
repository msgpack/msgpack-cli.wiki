# Packer.Pack Method (Int16)
 

Packs <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_self">Int16</a> value to current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Packer Pack(
	short value
)
```

**VB**<br />
``` VB
Public Function Pack ( 
	value As Short
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim value As Short
Dim returnValue As Packer

returnValue = instance.Pack(value)
```

**C++**<br />
``` C++
public:
Packer^ Pack(
	short value
)
```

**F#**<br />
``` F#
member Pack : 
        value : int16 -> Packer 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_self">System.Int16</a><br /><a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_self">Int16</a> value.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />This instance.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_self">ObjectDisposedException</a></td><td>This instance has been disposed.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_Pack">Pack Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />