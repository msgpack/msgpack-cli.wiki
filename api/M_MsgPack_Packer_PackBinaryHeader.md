# Packer.PackBinaryHeader Method 
 

Bookkeep byte length to be packed on current stream as the bytes do not represent well formed encoded string.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Packer PackBinaryHeader(
	int length
)
```

**VB**<br />
``` VB
Public Function PackBinaryHeader ( 
	length As Integer
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim length As Integer
Dim returnValue As Packer

returnValue = instance.PackBinaryHeader(length)
```

**C++**<br />
``` C++
public:
Packer^ PackBinaryHeader(
	int length
)
```

**F#**<br />
``` F#
member PackBinaryHeader : 
        length : int -> Packer 

```


#### Parameters
&nbsp;<dl><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />Byte length.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />This instance.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_self">ObjectDisposedException</a></td><td>This instance has been disposed.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />