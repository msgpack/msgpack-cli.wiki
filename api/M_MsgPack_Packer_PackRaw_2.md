# Packer.PackRaw Method (IList(Byte))
 

Packs specified byte stream to current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Packer PackRaw(
	IList<byte> value
)
```

**VB**<br />
``` VB
Public Function PackRaw ( 
	value As IList(Of Byte)
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim value As IList(Of Byte)
Dim returnValue As Packer

returnValue = instance.PackRaw(value)
```

**C++**<br />
``` C++
public:
Packer^ PackRaw(
	IList<unsigned char>^ value
)
```

**F#**<br />
``` F#
member PackRaw : 
        value : IList<byte> -> Packer 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_self">System.Collections.Generic.IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>)<br />Source bytes its size is known.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />This instance.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_self">ObjectDisposedException</a></td><td>This instance has been disposed.</td></tr></table>

## Remarks
This method use str types (previously known as raw types) for compability.

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_PackRaw">PackRaw Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />