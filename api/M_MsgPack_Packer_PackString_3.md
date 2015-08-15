# Packer.PackString Method (String, Encoding)
 

Packs specified string to current stream with specified <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Packer PackString(
	string value,
	Encoding encoding
)
```

**VB**<br />
``` VB
Public Function PackString ( 
	value As String,
	encoding As Encoding
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim value As String
Dim encoding As Encoding
Dim returnValue As Packer

returnValue = instance.PackString(value, 
	encoding)
```

**C++**<br />
``` C++
public:
Packer^ PackString(
	String^ value, 
	Encoding^ encoding
)
```

**F#**<br />
``` F#
member PackString : 
        value : string * 
        encoding : Encoding -> Packer 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">System.String</a><br />Source string.</dd><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">System.Text.Encoding</a><br /><a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a> to be used.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />This instance.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_self">ObjectDisposedException</a></td><td>This instance has been disposed.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_PackString">PackString Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />