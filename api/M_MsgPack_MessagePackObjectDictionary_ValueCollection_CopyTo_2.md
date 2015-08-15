# MessagePackObjectDictionary.ValueCollection.CopyTo Method (Int32, MessagePackObject[], Int32, Int32)
 

Copies a range of elements from this collection to a compatible one-dimensional array, starting at the specified index of the target array.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public void CopyTo(
	int index,
	MessagePackObject[] array,
	int arrayIndex,
	int count
)
```

**VB**<br />
``` VB
Public Sub CopyTo ( 
	index As Integer,
	array As MessagePackObject(),
	arrayIndex As Integer,
	count As Integer
)
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary.ValueCollection
Dim index As Integer
Dim array As MessagePackObject()
Dim arrayIndex As Integer
Dim count As Integer

instance.CopyTo(index, array, arrayIndex, 
	count)
```

**C++**<br />
``` C++
public:
void CopyTo(
	int index, 
	array<MessagePackObject>^ array, 
	int arrayIndex, 
	int count
)
```

**F#**<br />
``` F#
member CopyTo : 
        index : int * 
        array : MessagePackObject[] * 
        arrayIndex : int * 
        count : int -> unit 

```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />The zero-based index in the source dictionary at which copying begins.</dd><dt>array</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a>[]<br />The one-dimensional <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_self">Array</a> that is the destination of the elements copied from this dictionary. The <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_self">Array</a> must have zero-based indexing.</dd><dt>arrayIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />The zero-based index in *array* at which copying begins.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />The number of elements to copy.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary_ValueCollection">MessagePackObjectDictionary.ValueCollection Class</a><br /><a href="Overload_MsgPack_MessagePackObjectDictionary_ValueCollection_CopyTo">CopyTo Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />