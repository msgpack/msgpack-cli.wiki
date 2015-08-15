# Packer.PackRawHeader Method 
 

**Note: This API is now obsolete.**

Bookkeep byte length to be packed on current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use PackStringHeader(Int32) or Use PackBinaryHeader(Int32) instead.")]
public Packer PackRawHeader(
	int length
)
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use PackStringHeader(Int32) or Use PackBinaryHeader(Int32) instead.")>
Public Function PackRawHeader ( 
	length As Integer
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim length As Integer
Dim returnValue As Packer

returnValue = instance.PackRawHeader(length)
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"Use PackStringHeader(Int32) or Use PackBinaryHeader(Int32) instead.")]
Packer^ PackRawHeader(
	int length
)
```

**F#**<br />
``` F#
[<ObsoleteAttribute("Use PackStringHeader(Int32) or Use PackBinaryHeader(Int32) instead.")>]
member PackRawHeader : 
        length : int -> Packer 

```


#### Parameters
&nbsp;<dl><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />Byte length.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />This instance.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_self">ObjectDisposedException</a></td><td>This instance has been disposed.</td></tr></table>

## Remarks
This method acts as alias of <a href="M_MsgPack_Packer_PackStringHeader">PackStringHeader(Int32)</a> for compatibility.

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />