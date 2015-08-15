# Packer.PackStringCore Method (String, Encoding)
 

Packs specified string to current stream with specified <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected virtual void PackStringCore(
	string value,
	Encoding encoding
)
```

**VB**<br />
``` VB
Protected Overridable Sub PackStringCore ( 
	value As String,
	encoding As Encoding
)
```

**VB Usage**<br />
``` VB Usage
Dim value As String
Dim encoding As Encoding

Me.PackStringCore(value, encoding)
```

**C++**<br />
``` C++
protected:
virtual void PackStringCore(
	String^ value, 
	Encoding^ encoding
)
```

**F#**<br />
``` F#
abstract PackStringCore : 
        value : string * 
        encoding : Encoding -> unit 
override PackStringCore : 
        value : string * 
        encoding : Encoding -> unit 
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">System.String</a><br />Source string.</dd><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">System.Text.Encoding</a><br /><a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a> to be used.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_PackStringCore">PackStringCore Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />