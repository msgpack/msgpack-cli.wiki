# Packer.WriteBytes Method (ICollection(Byte))
 

Writes specified bytes to stream using implementation specific most efficient manner.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected virtual void WriteBytes(
	ICollection<byte> value
)
```

**VB**<br />
``` VB
Protected Overridable Sub WriteBytes ( 
	value As ICollection(Of Byte)
)
```

**VB Usage**<br />
``` VB Usage
Dim value As ICollection(Of Byte)

Me.WriteBytes(value)
```

**C++**<br />
``` C++
protected:
virtual void WriteBytes(
	ICollection<unsigned char>^ value
)
```

**F#**<br />
``` F#
abstract WriteBytes : 
        value : ICollection<byte> -> unit 
override WriteBytes : 
        value : ICollection<byte> -> unit 
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_self">System.Collections.Generic.ICollection</a>(<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>)<br />Collection of bytes to be written.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_WriteBytes">WriteBytes Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />