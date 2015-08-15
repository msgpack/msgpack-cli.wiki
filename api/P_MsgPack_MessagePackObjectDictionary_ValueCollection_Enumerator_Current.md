# MessagePackObjectDictionary.ValueCollection.Enumerator.Current Property 
 

Gets the element at the current position of the enumerator.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackObject Current { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Current As MessagePackObject
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary.ValueCollection.Enumerator
Dim value As MessagePackObject

value = instance.Current

```

**C++**<br />
``` C++
public:
virtual property MessagePackObject Current {
	MessagePackObject get () sealed;
}
```

**F#**<br />
``` F#
abstract Current : MessagePackObject with get
override Current : MessagePackObject with get
```


#### Property Value
Type: <a href="T_MsgPack_MessagePackObject">MessagePackObject</a><br />The element in the underlying collection at the current position of the enumerator.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/58e146b7" target="_self">IEnumerator(T).Current</a><br />

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary_ValueCollection_Enumerator">MessagePackObjectDictionary.ValueCollection.Enumerator Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />