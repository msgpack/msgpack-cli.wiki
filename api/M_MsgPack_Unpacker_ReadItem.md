# Unpacker.ReadItem Method 
 

Gets a current item or collection as single <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> from the stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public Nullable<MessagePackObject> ReadItem()
```

**VB**<br />
``` VB
Public Function ReadItem As Nullable(Of MessagePackObject)
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim returnValue As Nullable(Of MessagePackObject)

returnValue = instance.ReadItem()
```

**C++**<br />
``` C++
public:
Nullable<MessagePackObject> ReadItem()
```

**F#**<br />
``` F#
member ReadItem : unit -> Nullable<MessagePackObject> 

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_self">Nullable</a>(<a href="T_MsgPack_MessagePackObject">MessagePackObject</a>)<br />A read item or collection from the stream. Or `null` when stream is ended.

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />