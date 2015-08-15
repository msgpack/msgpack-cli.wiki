# Unpacker.EndReadSubtree Method 
 

Ends the read subtree.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected virtual void EndReadSubtree()
```

**VB**<br />
``` VB
Protected Overridable Sub EndReadSubtree
```

**VB Usage**<br />
``` VB Usage

Me.EndReadSubtree()
```

**C++**<br />
``` C++
protected:
virtual void EndReadSubtree()
```

**F#**<br />
``` F#
abstract EndReadSubtree : unit -> unit 
override EndReadSubtree : unit -> unit 
```


## Remarks
This method only be called from subtree unpacker. Custom subtree unpacker implementation must call this method from its <a href="M_MsgPack_Unpacker_Dispose_1">Dispose(Boolean)</a> method.

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />