# Packer.PackExtendedTypeValue Method (MessagePackExtendedTypeObject)
 

Packs an extended type value.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Packer PackExtendedTypeValue(
	MessagePackExtendedTypeObject mpeto
)
```

**VB**<br />
``` VB
Public Function PackExtendedTypeValue ( 
	mpeto As MessagePackExtendedTypeObject
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim mpeto As MessagePackExtendedTypeObject
Dim returnValue As Packer

returnValue = instance.PackExtendedTypeValue(mpeto)
```

**C++**<br />
``` C++
public:
Packer^ PackExtendedTypeValue(
	MessagePackExtendedTypeObject mpeto
)
```

**F#**<br />
``` F#
member PackExtendedTypeValue : 
        mpeto : MessagePackExtendedTypeObject -> Packer 

```


#### Parameters
&nbsp;<dl><dt>mpeto</dt><dd>Type: <a href="T_MsgPack_MessagePackExtendedTypeObject">MsgPack.MessagePackExtendedTypeObject</a><br />A <a href="T_MsgPack_MessagePackExtendedTypeObject">MessagePackExtendedTypeObject</a> to be packed.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />This instance.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td><a href="P_MsgPack_MessagePackExtendedTypeObject_IsValid">IsValid</a> of *mpeto* is `false`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_self">InvalidOperationException</a></td><td><a href="P_MsgPack_Packer_CompatibilityOptions">CompatibilityOptions</a> property contains <a href="T_MsgPack_PackerCompatibilityOptions">ProhibitExtendedTypeObjects</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_self">ObjectDisposedException</a></td><td>This instance has been disposed.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_PackExtendedTypeValue">PackExtendedTypeValue Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />