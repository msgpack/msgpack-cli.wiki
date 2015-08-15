# Packer.PackBinary Method (IEnumerable(Byte))
 

Packs specified byte stream to current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Packer PackBinary(
	IEnumerable<byte> value
)
```

**VB**<br />
``` VB
Public Function PackBinary ( 
	value As IEnumerable(Of Byte)
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim value As IEnumerable(Of Byte)
Dim returnValue As Packer

returnValue = instance.PackBinary(value)
```

**C++**<br />
``` C++
public:
Packer^ PackBinary(
	IEnumerable<unsigned char>^ value
)
```

**F#**<br />
``` F#
member PackBinary : 
        value : IEnumerable<byte> -> Packer 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_self">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>)<br />Source bytes its size is not known.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />This instance.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_self">ObjectDisposedException</a></td><td>This instance has been disposed.</td></tr></table>

## Remarks
This method use bin types unless <a href="P_MsgPack_Packer_CompatibilityOptions">CompatibilityOptions</a> contains <a href="T_MsgPack_PackerCompatibilityOptions">PackBinaryAsRaw</a>.

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_PackBinary">PackBinary Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />