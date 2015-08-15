# Unpacker.SkipCore Method 
 

Skips the subtree where the root is the current entry, and returns skipped byte length.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected abstract Nullable<long> SkipCore()
```

**VB**<br />
``` VB
Protected MustOverride Function SkipCore As Nullable(Of Long)
```

**VB Usage**<br />
``` VB Usage
Dim returnValue As Nullable(Of Long)

returnValue = Me.SkipCore()
```

**C++**<br />
``` C++
protected:
virtual Nullable<long long> SkipCore() abstract
```

**F#**<br />
``` F#
abstract SkipCore : unit -> Nullable<int64> 

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_self">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a>)<br />Skipped byte length. If the subtree is not completed, then `null`.

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />