# Unpacker.ReadItemData Method 
 

Gets a current item or collection as single <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> from the stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackObject ReadItemData()
```

**VB**<br />
``` VB
Public Function ReadItemData As MessagePackObject
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim returnValue As MessagePackObject

returnValue = instance.ReadItemData()
```

**C++**<br />
``` C++
public:
MessagePackObject ReadItemData()
```

**F#**<br />
``` F#
member ReadItemData : unit -> MessagePackObject 

```


#### Return Value
Type: <a href="T_MsgPack_MessagePackObject">MessagePackObject</a><br />A read item or collection from the stream.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_MsgPack_InvalidMessagePackStreamException">InvalidMessagePackStreamException</a></td><td>The stream unexpectedly ends.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />