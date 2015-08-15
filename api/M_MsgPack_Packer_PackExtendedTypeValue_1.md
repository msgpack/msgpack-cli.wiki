# Packer.PackExtendedTypeValue Method (Byte, Byte[])
 

Packs an extended type value.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Packer PackExtendedTypeValue(
	byte typeCode,
	byte[] body
)
```

**VB**<br />
``` VB
Public Function PackExtendedTypeValue ( 
	typeCode As Byte,
	body As Byte()
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim typeCode As Byte
Dim body As Byte()
Dim returnValue As Packer

returnValue = instance.PackExtendedTypeValue(typeCode, 
	body)
```

**C++**<br />
``` C++
public:
Packer^ PackExtendedTypeValue(
	unsigned char typeCode, 
	array<unsigned char>^ body
)
```

**F#**<br />
``` F#
member PackExtendedTypeValue : 
        typeCode : byte * 
        body : byte[] -> Packer 

```


#### Parameters
&nbsp;<dl><dt>typeCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a><br />A type code of the extended type value.</dd><dt>body</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a>[]<br />A binary value portion of the extended type value.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />This instance.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*body* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_self">InvalidOperationException</a></td><td><a href="P_MsgPack_Packer_CompatibilityOptions">CompatibilityOptions</a> property contains <a href="T_MsgPack_PackerCompatibilityOptions">ProhibitExtendedTypeObjects</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_self">ObjectDisposedException</a></td><td>This instance has been disposed.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_PackExtendedTypeValue">PackExtendedTypeValue Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />