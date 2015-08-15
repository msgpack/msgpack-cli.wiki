# Packer.PackArrayHeaderCore Method 
 

Bookkeep array length to be packed on current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected void PackArrayHeaderCore(
	int count
)
```

**VB**<br />
``` VB
Protected Sub PackArrayHeaderCore ( 
	count As Integer
)
```

**VB Usage**<br />
``` VB Usage
Dim count As Integer

Me.PackArrayHeaderCore(count)
```

**C++**<br />
``` C++
protected:
void PackArrayHeaderCore(
	int count
)
```

**F#**<br />
``` F#
member PackArrayHeaderCore : 
        count : int -> unit 

```


#### Parameters
&nbsp;<dl><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />Array length.</dd></dl>

#### Return Value
Type: <br />This instance.

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />