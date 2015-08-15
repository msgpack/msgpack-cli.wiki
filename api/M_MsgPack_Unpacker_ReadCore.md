# Unpacker.ReadCore Method 
 

Reads next Message Pack entry.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected abstract bool ReadCore()
```

**VB**<br />
``` VB
Protected MustOverride Function ReadCore As Boolean
```

**VB Usage**<br />
``` VB Usage
Dim returnValue As Boolean

returnValue = Me.ReadCore()
```

**C++**<br />
``` C++
protected:
virtual bool ReadCore() abstract
```

**F#**<br />
``` F#
abstract ReadCore : unit -> bool 

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a><br />`true`, if position is sucessfully move to next entry; `false`, if position reaches the tail of the Message Pack stream.

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />