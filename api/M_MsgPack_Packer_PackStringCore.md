# Packer.PackStringCore Method (IEnumerable(Char), Encoding)
 

Packs specified char stream to current stream with specified <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected virtual void PackStringCore(
	IEnumerable<char> value,
	Encoding encoding
)
```

**VB**<br />
``` VB
Protected Overridable Sub PackStringCore ( 
	value As IEnumerable(Of Char),
	encoding As Encoding
)
```

**VB Usage**<br />
``` VB Usage
Dim value As IEnumerable(Of Char)
Dim encoding As Encoding

Me.PackStringCore(value, encoding)
```

**C++**<br />
``` C++
protected:
virtual void PackStringCore(
	IEnumerable<wchar_t>^ value, 
	Encoding^ encoding
)
```

**F#**<br />
``` F#
abstract PackStringCore : 
        value : IEnumerable<char> * 
        encoding : Encoding -> unit 
override PackStringCore : 
        value : IEnumerable<char> * 
        encoding : Encoding -> unit 
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_self">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_self">Char</a>)<br />Source chars its size is not known.</dd><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">System.Text.Encoding</a><br /><a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a> to be used.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_PackStringCore">PackStringCore Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />