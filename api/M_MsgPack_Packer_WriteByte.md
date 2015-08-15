# Packer.WriteByte Method 
 

When overridden by derived class, writes specified byte to stream using implementation specific manner.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected abstract void WriteByte(
	byte value
)
```

**VB**<br />
``` VB
Protected MustOverride Sub WriteByte ( 
	value As Byte
)
```

**VB Usage**<br />
``` VB Usage
Dim value As Byte

Me.WriteByte(value)
```

**C++**<br />
``` C++
protected:
virtual void WriteByte(
	unsigned char value
) abstract
```

**F#**<br />
``` F#
abstract WriteByte : 
        value : byte -> unit 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a><br />A byte to be written.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />