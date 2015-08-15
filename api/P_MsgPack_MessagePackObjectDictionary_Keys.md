# MessagePackObjectDictionary.Keys Property 
 

Gets an <a href="T_MsgPack_MessagePackObjectDictionary_KeySet">MessagePackObjectDictionary.KeySet</a> containing the keys of the <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackObjectDictionary.KeySet Keys { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Keys As MessagePackObjectDictionary.KeySet
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary
Dim value As MessagePackObjectDictionary.KeySet

value = instance.Keys

```

**C++**<br />
``` C++
public:
property MessagePackObjectDictionary.KeySet^ Keys {
	MessagePackObjectDictionary.KeySet^ get ();
}
```

**F#**<br />
``` F#
member Keys : MessagePackObjectDictionary.KeySet with get

```


#### Property Value
Type: <a href="T_MsgPack_MessagePackObjectDictionary_KeySet">MessagePackObjectDictionary.KeySet</a><br />\[Missing <value> documentation for "P:MsgPack.MessagePackObjectDictionary.Keys"\]

#### Return Value
Type: <a href="T_MsgPack_MessagePackObjectDictionary_KeySet">MessagePackObjectDictionary.KeySet</a><br />An <a href="T_MsgPack_MessagePackObjectDictionary_KeySet">MessagePackObjectDictionary.KeySet</a> containing the keys of the object. This value will not be `null`.

## Remarks
This operation is an O(1) operation.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />