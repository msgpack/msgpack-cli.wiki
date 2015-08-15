# Unpacker.ItemsCount Property 
 

Gets the items count for current array or map.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public abstract long ItemsCount { get; }
```

**VB**<br />
``` VB
Public MustOverride ReadOnly Property ItemsCount As Long
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim value As Long

value = instance.ItemsCount

```

**C++**<br />
``` C++
public:
virtual property long long ItemsCount {
	long long get () abstract;
}
```

**F#**<br />
``` F#
abstract ItemsCount : int64 with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_self">Int64</a><br />The items count for current array or map.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_self">InvalidOperationException</a></td><td>Both of the <a href="P_MsgPack_Unpacker_IsArrayHeader">IsArrayHeader</a> and <a href="P_MsgPack_Unpacker_IsMapHeader">IsMapHeader</a> are `false`.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />