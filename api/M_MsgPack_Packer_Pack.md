# Packer.Pack Method (Boolean)
 

Packs <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a> value to current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Packer Pack(
	bool value
)
```

**VB**<br />
``` VB
Public Function Pack ( 
	value As Boolean
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim value As Boolean
Dim returnValue As Packer

returnValue = instance.Pack(value)
```

**C++**<br />
``` C++
public:
Packer^ Pack(
	bool value
)
```

**F#**<br />
``` F#
member Pack : 
        value : bool -> Packer 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">System.Boolean</a><br /><a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a> value.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />This instance.

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_Pack">Pack Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />