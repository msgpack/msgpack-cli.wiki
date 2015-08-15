# Packer.PackBinaryHeaderCore Method 
 

Bookkeep byte length to be packed on current stream as the bytes do not represent well formed encoded string.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected void PackBinaryHeaderCore(
	int length
)
```

**VB**<br />
``` VB
Protected Sub PackBinaryHeaderCore ( 
	length As Integer
)
```

**VB Usage**<br />
``` VB Usage
Dim length As Integer

Me.PackBinaryHeaderCore(length)
```

**C++**<br />
``` C++
protected:
void PackBinaryHeaderCore(
	int length
)
```

**F#**<br />
``` F#
member PackBinaryHeaderCore : 
        length : int -> unit 

```


#### Parameters
&nbsp;<dl><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />Byte length.</dd></dl>

#### Return Value
Type: <br />This instance.

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />