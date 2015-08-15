# Packer.PackRawHeaderCore Method 
 

**Note: This API is now obsolete.**

Bookkeep byte length to be packed on current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use PackStringHeaderCore(Int32) or Use PackBinaryHeaderCore(Int32) instead.")]
protected void PackRawHeaderCore(
	int length
)
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use PackStringHeaderCore(Int32) or Use PackBinaryHeaderCore(Int32) instead.")>
Protected Sub PackRawHeaderCore ( 
	length As Integer
)
```

**VB Usage**<br />
``` VB Usage
Dim length As Integer

Me.PackRawHeaderCore(length)
```

**C++**<br />
``` C++
protected:
[ObsoleteAttribute(L"Use PackStringHeaderCore(Int32) or Use PackBinaryHeaderCore(Int32) instead.")]
void PackRawHeaderCore(
	int length
)
```

**F#**<br />
``` F#
[<ObsoleteAttribute("Use PackStringHeaderCore(Int32) or Use PackBinaryHeaderCore(Int32) instead.")>]
member PackRawHeaderCore : 
        length : int -> unit 

```


#### Parameters
&nbsp;<dl><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />Byte length.</dd></dl>

#### Return Value
Type: <br />This instance.

## Remarks
This method acts as alias of <a href="M_MsgPack_Packer_PackStringHeaderCore">PackStringHeaderCore(Int32)</a> for compatibility.

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />