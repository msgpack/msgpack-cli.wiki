# MessagePackObject.IsTypeOf Method (Type)
 

Determine whether the underlying value of this instance is specified type or not.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Nullable<bool> IsTypeOf(
	Type type
)
```

**VB**<br />
``` VB
Public Function IsTypeOf ( 
	type As Type
) As Nullable(Of Boolean)
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObject
Dim type As Type
Dim returnValue As Nullable(Of Boolean)

returnValue = instance.IsTypeOf(type)
```

**C++**<br />
``` C++
public:
Nullable<bool> IsTypeOf(
	Type^ type
)
```

**F#**<br />
``` F#
member IsTypeOf : 
        type : Type -> Nullable<bool> 

```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />Target type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_self">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">Boolean</a>)<br />If the underlying value of this instance is *type* then true, otherwise false.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*type* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="Overload_MsgPack_MessagePackObject_IsTypeOf">IsTypeOf Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />