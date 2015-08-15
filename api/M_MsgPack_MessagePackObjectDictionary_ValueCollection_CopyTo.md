# MessagePackObjectDictionary.ValueCollection.CopyTo Method (MessagePackObject[])
 

Copies the entire collection to a compatible one-dimensional array, starting at the beginning of the target array.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public void CopyTo(
	MessagePackObject[] array
)
```

**VB**<br />
``` VB
Public Sub CopyTo ( 
	array As MessagePackObject()
)
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary.ValueCollection
Dim array As MessagePackObject()

instance.CopyTo(array)
```

**C++**<br />
``` C++
public:
void CopyTo(
	array<MessagePackObject>^ array
)
```

**F#**<br />
``` F#
member CopyTo : 
        array : MessagePackObject[] -> unit 

```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a>[]<br />The one-dimensional <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_self">Array</a> that is the destination of the elements copied from this dictionary. The <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_self">Array</a> must have zero-based indexing.</dd></dl>

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary_ValueCollection">MessagePackObjectDictionary.ValueCollection Class</a><br /><a href="Overload_MsgPack_MessagePackObjectDictionary_ValueCollection_CopyTo">CopyTo Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />