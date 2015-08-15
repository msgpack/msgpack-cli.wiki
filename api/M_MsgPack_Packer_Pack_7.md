# Packer.Pack Method (Nullable(Byte))
 

Pack nullable <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> value.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Packer Pack(
	Nullable<byte> value
)
```

**VB**<br />
``` VB
Public Function Pack ( 
	value As Nullable(Of Byte)
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim value As Nullable(Of Byte)
Dim returnValue As Packer

returnValue = instance.Pack(value)
```

**C++**<br />
``` C++
public:
Packer^ Pack(
	Nullable<unsigned char> value
)
```

**F#**<br />
``` F#
member Pack : 
        value : Nullable<byte> -> Packer 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_self">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>)<br />Value to serialize.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />This packer instance.

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_Pack">Pack Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />