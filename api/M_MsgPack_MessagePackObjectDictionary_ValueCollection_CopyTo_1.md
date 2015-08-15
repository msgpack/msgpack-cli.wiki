# MessagePackObjectDictionary.ValueCollection.CopyTo Method (MessagePackObject[], Int32)
 

Copies the entire collection to a compatible one-dimensional array, starting at the specified index of the target array.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public void CopyTo(
	MessagePackObject[] array,
	int arrayIndex
)
```

**VB**<br />
``` VB
Public Sub CopyTo ( 
	array As MessagePackObject(),
	arrayIndex As Integer
)
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary.ValueCollection
Dim array As MessagePackObject()
Dim arrayIndex As Integer

instance.CopyTo(array, arrayIndex)
```

**C++**<br />
``` C++
public:
virtual void CopyTo(
	array<MessagePackObject>^ array, 
	int arrayIndex
) sealed
```

**F#**<br />
``` F#
abstract CopyTo : 
        array : MessagePackObject[] * 
        arrayIndex : int -> unit 
override CopyTo : 
        array : MessagePackObject[] * 
        arrayIndex : int -> unit 
```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a>[]<br />The one-dimensional <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_self">Array</a> that is the destination of the elements copied from this dictionary. The <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_self">Array</a> must have zero-based indexing.</dd><dt>arrayIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />The zero-based index in *array* at which copying begins.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/0efx51xw" target="_self">ICollection(T).CopyTo(T[], Int32)</a><br />

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary_ValueCollection">MessagePackObjectDictionary.ValueCollection Class</a><br /><a href="Overload_MsgPack_MessagePackObjectDictionary_ValueCollection_CopyTo">CopyTo Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />