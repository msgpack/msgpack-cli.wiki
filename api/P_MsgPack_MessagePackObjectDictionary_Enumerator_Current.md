# MessagePackObjectDictionary.Enumerator.Current Property 
 

Gets the element at the current position of the enumerator.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public KeyValuePair<MessagePackObject, MessagePackObject> Current { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Current As KeyValuePair(Of MessagePackObject, MessagePackObject)
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary.Enumerator
Dim value As KeyValuePair(Of MessagePackObject, MessagePackObject)

value = instance.Current

```

**C++**<br />
``` C++
public:
virtual property KeyValuePair<MessagePackObject, MessagePackObject> Current {
	KeyValuePair<MessagePackObject, MessagePackObject> get () sealed;
}
```

**F#**<br />
``` F#
abstract Current : KeyValuePair<MessagePackObject, MessagePackObject> with get
override Current : KeyValuePair<MessagePackObject, MessagePackObject> with get
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_self">KeyValuePair</a>(<a href="T_MsgPack_MessagePackObject">MessagePackObject</a>, <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>)<br />The element in the underlying collection at the current position of the enumerator.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/58e146b7" target="_self">IEnumerator(T).Current</a><br />

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary_Enumerator">MessagePackObjectDictionary.Enumerator Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />