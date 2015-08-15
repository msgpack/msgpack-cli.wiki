# MessagePackObject.IsTypeOf(*T*) Method 
 

Determine whether the underlying value of this instance is specified type or not.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Nullable<bool> IsTypeOf<T>()

```

**VB**<br />
``` VB
Public Function IsTypeOf(Of T) As Nullable(Of Boolean)
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObject
Dim returnValue As Nullable(Of Boolean)

returnValue = instance.IsTypeOf()
```

**C++**<br />
``` C++
public:
generic<typename T>
Nullable<bool> IsTypeOf()
```

**F#**<br />
``` F#
member IsTypeOf : unit -> Nullable<bool> 

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Target type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_self">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a>)<br />If the underlying value of this instance is *T* then true, otherwise false.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="Overload_MsgPack_MessagePackObject_IsTypeOf">IsTypeOf Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />