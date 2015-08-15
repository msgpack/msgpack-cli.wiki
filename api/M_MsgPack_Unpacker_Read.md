# Unpacker.Read Method 
 

Reads next Message Pack entry.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public bool Read()
```

**VB**<br />
``` VB
Public Function Read As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim returnValue As Boolean

returnValue = instance.Read()
```

**C++**<br />
``` C++
public:
bool Read()
```

**F#**<br />
``` F#
member Read : unit -> bool 

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true`, if position is sucessfully move to next entry; `false`, if position reaches the tail of the Message Pack stream.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_self">InvalidOperationException</a></td><td>This instance is in 'subtree' mode.</td></tr><tr><td><a href="T_MsgPack_InvalidMessagePackStreamException">InvalidMessagePackStreamException</a></td><td>The underying stream unexpectedly ended.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />