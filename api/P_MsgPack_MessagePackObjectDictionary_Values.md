# MessagePackObjectDictionary.Values Property 
 

Gets an <a href="T_MsgPack_MessagePackObjectDictionary_ValueCollection">MessagePackObjectDictionary.ValueCollection</a> containing the values of the <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackObjectDictionary.ValueCollection Values { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Values As MessagePackObjectDictionary.ValueCollection
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary
Dim value As MessagePackObjectDictionary.ValueCollection

value = instance.Values

```

**C++**<br />
``` C++
public:
property MessagePackObjectDictionary.ValueCollection^ Values {
	MessagePackObjectDictionary.ValueCollection^ get ();
}
```

**F#**<br />
``` F#
member Values : MessagePackObjectDictionary.ValueCollection with get

```


#### Property Value
Type: <a href="T_MsgPack_MessagePackObjectDictionary_ValueCollection">MessagePackObjectDictionary.ValueCollection</a><br />\[Missing <value> documentation for "P:MsgPack.MessagePackObjectDictionary.Values"\]

#### Return Value
Type: <a href="T_MsgPack_MessagePackObjectDictionary_ValueCollection">MessagePackObjectDictionary.ValueCollection</a><br />An <a href="T_MsgPack_MessagePackObjectDictionary_ValueCollection">MessagePackObjectDictionary.ValueCollection</a> containing the values of the object. This value will not be `null`.

## Remarks
This operation is an O(1) operation.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />