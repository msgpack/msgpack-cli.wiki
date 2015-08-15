# MessagePackObjectDictionary.Freeze Method 
 

Freezes this instance.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackObjectDictionary Freeze()
```

**VB**<br />
``` VB
Public Function Freeze As MessagePackObjectDictionary
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary
Dim returnValue As MessagePackObjectDictionary

returnValue = instance.Freeze()
```

**C++**<br />
``` C++
public:
MessagePackObjectDictionary^ Freeze()
```

**F#**<br />
``` F#
member Freeze : unit -> MessagePackObjectDictionary 

```


#### Return Value
Type: <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a><br />This instance itself. This value will not be `null` and its <a href="P_MsgPack_MessagePackObjectDictionary_IsFrozen">IsFrozen</a> is `true`.

## Remarks
This method freezes this instance itself. This operation is an O(1) operation.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />