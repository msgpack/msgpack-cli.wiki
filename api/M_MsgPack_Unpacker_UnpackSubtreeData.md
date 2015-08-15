# Unpacker.UnpackSubtreeData Method 
 

Unpacks current subtree and returns subtree root as array or map.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackObject UnpackSubtreeData()
```

**VB**<br />
``` VB
Public Function UnpackSubtreeData As MessagePackObject
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim returnValue As MessagePackObject

returnValue = instance.UnpackSubtreeData()
```

**C++**<br />
``` C++
public:
MessagePackObject UnpackSubtreeData()
```

**F#**<br />
``` F#
member UnpackSubtreeData : unit -> MessagePackObject 

```


#### Return Value
Type: <a href="T_MsgPack_MessagePackObject">MessagePackObject</a><br />An unpacked array or map when current position is array or map header. Or <a href="P_MsgPack_Unpacker_LastReadData">LastReadData</a> when current position is not array nor map header.

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />