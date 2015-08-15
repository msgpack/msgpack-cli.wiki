# Packer.Pack Method (Nullable(UInt32))
 

Pack nullable <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_self">UInt32</a> value.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[CLSCompliantAttribute(false)]
public Packer Pack(
	Nullable<uint> value
)
```

**VB**<br />
``` VB
<CLSCompliantAttribute(false)>
Public Function Pack ( 
	value As Nullable(Of UInteger)
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim value As Nullable(Of UInteger)
Dim returnValue As Packer

returnValue = instance.Pack(value)
```

**C++**<br />
``` C++
public:
[CLSCompliantAttribute(false)]
Packer^ Pack(
	Nullable<unsigned int> value
)
```

**F#**<br />
``` F#
[<CLSCompliantAttribute(false)>]
member Pack : 
        value : Nullable<uint32> -> Packer 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_self">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_self">UInt32</a>)<br />Value to serialize.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />This packer instance.

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_Pack">Pack Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />