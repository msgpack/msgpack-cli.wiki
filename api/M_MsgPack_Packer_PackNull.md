# Packer.PackNull Method 
 

Packs a null value to current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Packer PackNull()
```

**VB**<br />
``` VB
Public Function PackNull As Packer
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim returnValue As Packer

returnValue = instance.PackNull()
```

**C++**<br />
``` C++
public:
Packer^ PackNull()
```

**F#**<br />
``` F#
member PackNull : unit -> Packer 

```


#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />This instance.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_self">ObjectDisposedException</a></td><td>This instance has been disposed.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />