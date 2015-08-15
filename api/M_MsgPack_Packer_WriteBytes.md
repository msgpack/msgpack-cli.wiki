# Packer.WriteBytes Method (Byte[], Boolean)
 

Writes specified bytes to stream using implementation specific most efficient manner.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected virtual void WriteBytes(
	byte[] value,
	bool isImmutable
)
```

**VB**<br />
``` VB
Protected Overridable Sub WriteBytes ( 
	value As Byte(),
	isImmutable As Boolean
)
```

**VB Usage**<br />
``` VB Usage
Dim value As Byte()
Dim isImmutable As Boolean

Me.WriteBytes(value, isImmutable)
```

**C++**<br />
``` C++
protected:
virtual void WriteBytes(
	array<unsigned char>^ value, 
	bool isImmutable
)
```

**F#**<br />
``` F#
abstract WriteBytes : 
        value : byte[] * 
        isImmutable : bool -> unit 
override WriteBytes : 
        value : byte[] * 
        isImmutable : bool -> unit 
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a>[]<br />Bytes to be written.</dd><dt>isImmutable</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">System.Boolean</a><br />If the *value* can be treat as immutable (that is, can be used safely without copying) then `true`.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_WriteBytes">WriteBytes Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />