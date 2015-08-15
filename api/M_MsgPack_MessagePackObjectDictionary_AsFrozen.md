# MessagePackObjectDictionary.AsFrozen Method 
 

Gets a copy of this instance as frozen instance.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackObjectDictionary AsFrozen()
```

**VB**<br />
``` VB
Public Function AsFrozen As MessagePackObjectDictionary
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary
Dim returnValue As MessagePackObjectDictionary

returnValue = instance.AsFrozen()
```

**C++**<br />
``` C++
public:
MessagePackObjectDictionary^ AsFrozen()
```

**F#**<br />
``` F#
member AsFrozen : unit -> MessagePackObjectDictionary 

```


#### Return Value
Type: <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a><br />New <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a> instance which contains same items as this instance. This value will not be `null` and its <a href="P_MsgPack_MessagePackObjectDictionary_IsFrozen">IsFrozen</a> is `true`.

## Remarks
This method does not freeze this instance itself. This operation is an O(<em>N</em>) operation where <em>O(N)</em><a href="P_MsgPack_MessagePackObjectDictionary_Count">Count</a> of items.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />