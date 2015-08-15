# Packer.PackString Method (IEnumerable(Char), Encoding)
 

Packs specified char stream to current stream with specified <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Packer PackString(
	IEnumerable<char> value,
	Encoding encoding
)
```

**VB**<br />
``` VB
Public Function PackString ( 
	value As IEnumerable(Of Char),
	encoding As Encoding
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim value As IEnumerable(Of Char)
Dim encoding As Encoding
Dim returnValue As Packer

returnValue = instance.PackString(value, 
	encoding)
```

**C++**<br />
``` C++
public:
Packer^ PackString(
	IEnumerable<wchar_t>^ value, 
	Encoding^ encoding
)
```

**F#**<br />
``` F#
member PackString : 
        value : IEnumerable<char> * 
        encoding : Encoding -> Packer 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_self">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_self">Char</a>)<br />Source chars its size is not known.</dd><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">System.Text.Encoding</a><br /><a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a> to be used.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />This instance.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_self">ObjectDisposedException</a></td><td>This instance has been disposed.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_PackString">PackString Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />