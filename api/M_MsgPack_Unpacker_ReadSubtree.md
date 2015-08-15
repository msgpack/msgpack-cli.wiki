# Unpacker.ReadSubtree Method 
 

Starts unpacking of current subtree.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Unpacker ReadSubtree()
```

**VB**<br />
``` VB
Public Function ReadSubtree As Unpacker
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim returnValue As Unpacker

returnValue = instance.ReadSubtree()
```

**C++**<br />
``` C++
public:
Unpacker^ ReadSubtree()
```

**F#**<br />
``` F#
member ReadSubtree : unit -> Unpacker 

```


#### Return Value
Type: <a href="T_MsgPack_Unpacker">Unpacker</a><br /><a href="T_MsgPack_Unpacker">Unpacker</a> to unpack current subtree. This will not be `null`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_self">InvalidOperationException</a></td><td>This unpacker is not positioned on the header of array nor map. Or this unpacker already returned <a href="T_MsgPack_Unpacker">Unpacker</a> for subtree and it has not been closed yet.</td></tr></table>

## Remarks
While subtree unpacker is used, this instance will be 'locked' (called 'subtree' mode) and be unavailable. When you finish to unpack subtree, you must invoke <a href="M_MsgPack_Unpacker_Dispose">Dispose()</a>, or you faces <a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_self">InvalidOperationException</a> when you use the parent instance. Subtree unpacker can only unpack subtree, so you can handle collection deserialization easily.

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />