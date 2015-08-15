# Packer.PackArrayHeader(*TItem*) Method (IList(*TItem*))
 

Bookkeep collection count to be packed on current stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Packer PackArrayHeader<TItem>(
	IList<TItem> array
)

```

**VB**<br />
``` VB
Public Function PackArrayHeader(Of TItem) ( 
	array As IList(Of TItem)
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim instance As Packer
Dim array As IList(Of TItem)
Dim returnValue As Packer

returnValue = instance.PackArrayHeader(array)
```

**C++**<br />
``` C++
public:
generic<typename TItem>
Packer^ PackArrayHeader(
	IList<TItem>^ array
)
```

**F#**<br />
``` F#
member PackArrayHeader : 
        array : IList<'TItem> -> Packer 

```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_self">System.Collections.Generic.IList</a>(*TItem*)<br />Collection count to be written.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TItem</dt><dd>\[Missing <typeparam name="TItem"/> documentation for "M:MsgPack.Packer.PackArrayHeader``1(System.Collections.Generic.IList{``0})"\]</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />This instance.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_self">ObjectDisposedException</a></td><td>This instance has been disposed.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_PackArrayHeader">PackArrayHeader Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />