# SerializationExceptions.NewIsNotMapHeader Method <strong>This is intended to MsgPack for CLI internal use. Do not use this type from application directly.</strong> Returns new exception to notify that unpacker is not in the array header, that is the state is invalid.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static Exception NewIsNotMapHeader()
```

**VB**<br />
``` VB
Public Shared Function NewIsNotMapHeader As Exception
```

**VB Usage**<br />
``` VB Usage
Dim returnValue As Exception

returnValue = SerializationExceptions.NewIsNotMapHeader()
```

**C++**<br />
``` C++
public:
static Exception^ NewIsNotMapHeader()
```

**F#**<br />
``` F#
static member NewIsNotMapHeader : unit -> Exception 

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a> instance. It will not be `null`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationExceptions">SerializationExceptions Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />