# Packer.PackMapHeader(*TKey*, *TValue*) Method (IDictionary(*TKey*, *TValue*))
 

Bookkeep dictionary count to be packed on current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Packer PackMapHeader<TKey, TValue>(
	IDictionary<TKey, TValue> map
)

```

**VB**<br />
``` VB
Public Function PackMapHeader(Of TKey, TValue) ( 
	map As IDictionary(Of TKey, TValue)
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim map As IDictionary(Of TKey, TValue)
Dim returnValue As Packer

returnValue = instance.PackMapHeader(map)
```

**C++**<br />
``` C++
public:
generic<typename TKey, typename TValue>
Packer^ PackMapHeader(
	IDictionary<TKey, TValue>^ map
)
```

**F#**<br />
``` F#
member PackMapHeader : 
        map : IDictionary<'TKey, 'TValue> -> Packer 

```


#### Parameters
&nbsp;<dl><dt>map</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_self">System.Collections.Generic.IDictionary</a>(*TKey*, *TValue*)<br />Dictionary count to be written.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>\[Missing <typeparam name="TKey"/> documentation for "M:MsgPack.Packer.PackMapHeader``2(System.Collections.Generic.IDictionary{``0,``1})"\]</dd><dt>TValue</dt><dd>\[Missing <typeparam name="TValue"/> documentation for "M:MsgPack.Packer.PackMapHeader``2(System.Collections.Generic.IDictionary{``0,``1})"\]</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />This instance.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_self">ObjectDisposedException</a></td><td>This instance has been disposed.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_PackMapHeader">PackMapHeader Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />