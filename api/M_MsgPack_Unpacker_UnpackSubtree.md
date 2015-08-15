# Unpacker.UnpackSubtree Method 
 

Unpacks current subtree and returns subtree root as array or map.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Nullable<MessagePackObject> UnpackSubtree()
```

**VB**<br />
``` VB
Public Function UnpackSubtree As Nullable(Of MessagePackObject)
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim returnValue As Nullable(Of MessagePackObject)

returnValue = instance.UnpackSubtree()
```

**C++**<br />
``` C++
public:
Nullable<MessagePackObject> UnpackSubtree()
```

**F#**<br />
``` F#
member UnpackSubtree : unit -> Nullable<MessagePackObject> 

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_self">Nullable</a>(<a href="T_MsgPack_MessagePackObject">MessagePackObject</a>)<br />An unpacked array or map when current position is array or map header. `null` when current position is not array nor map header.

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />