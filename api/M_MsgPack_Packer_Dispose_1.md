# Packer.Dispose Method (Boolean)
 

When overridden by derived class, release all unmanaged resources, optionally release managed resources.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected virtual void Dispose(
	bool disposing
)
```

**VB**<br />
``` VB
Protected Overridable Sub Dispose ( 
	disposing As Boolean
)
```

**VB Usage**<br />
``` VB Usage
Dim disposing As Boolean

Me.Dispose(disposing)
```

**C++**<br />
``` C++
protected:
virtual void Dispose(
	bool disposing
)
```

**F#**<br />
``` F#
abstract Dispose : 
        disposing : bool -> unit 
override Dispose : 
        disposing : bool -> unit 
```


#### Parameters
&nbsp;<dl><dt>disposing</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">System.Boolean</a><br />If true, release managed resources too.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_Dispose">Dispose Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />