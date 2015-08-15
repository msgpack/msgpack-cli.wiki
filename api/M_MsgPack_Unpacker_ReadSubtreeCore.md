# Unpacker.ReadSubtreeCore Method 
 

Starts unpacking of current subtree.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected abstract Unpacker ReadSubtreeCore()
```

**VB**<br />
``` VB
Protected MustOverride Function ReadSubtreeCore As Unpacker
```

**VB Usage**<br />
``` VB Usage
Dim returnValue As Unpacker

returnValue = Me.ReadSubtreeCore()
```

**C++**<br />
``` C++
protected:
virtual Unpacker^ ReadSubtreeCore() abstract
```

**F#**<br />
``` F#
abstract ReadSubtreeCore : unit -> Unpacker 

```


#### Return Value
Type: <a href="T_MsgPack_Unpacker">Unpacker</a><br /><a href="T_MsgPack_Unpacker">Unpacker</a> to unpack current subtree. This will not be `null`.

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />