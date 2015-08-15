# Packer.Pack Method (Double)
 

Packs <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_self">Double</a> value to current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Packer Pack(
	double value
)
```

**VB**<br />
``` VB
Public Function Pack ( 
	value As Double
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim value As Double
Dim returnValue As Packer

returnValue = instance.Pack(value)
```

**C++**<br />
``` C++
public:
Packer^ Pack(
	double value
)
```

**F#**<br />
``` F#
member Pack : 
        value : float -> Packer 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_self">System.Double</a><br /><a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_self">Double</a> value.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />This instance.

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_Pack">Pack Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />