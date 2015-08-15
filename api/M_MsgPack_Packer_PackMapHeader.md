# Packer.PackMapHeader Method (Int32)
 

Bookkeep dictionary items count to be packed on current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Packer PackMapHeader(
	int count
)
```

**VB**<br />
``` VB
Public Function PackMapHeader ( 
	count As Integer
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim count As Integer
Dim returnValue As Packer

returnValue = instance.PackMapHeader(count)
```

**C++**<br />
``` C++
public:
Packer^ PackMapHeader(
	int count
)
```

**F#**<br />
``` F#
member PackMapHeader : 
        count : int -> Packer 

```


#### Parameters
&nbsp;<dl><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />Dictionary items count.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />This instance.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_self">ObjectDisposedException</a></td><td>This instance has been disposed.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_PackMapHeader">PackMapHeader Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />