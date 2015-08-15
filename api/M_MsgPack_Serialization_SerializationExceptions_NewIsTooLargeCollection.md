# SerializationExceptions.NewIsTooLargeCollection Method <strong>This is intended to MsgPack for CLI internal use. Do not use this type from application directly.</strong> Returns new exception to notify that the unpacking collection is too large to represents in the current runtime environment.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static Exception NewIsTooLargeCollection()
```

**VB**<br />
``` VB
Public Shared Function NewIsTooLargeCollection As Exception
```

**VB Usage**<br />
``` VB Usage
Dim returnValue As Exception

returnValue = SerializationExceptions.NewIsTooLargeCollection()
```

**C++**<br />
``` C++
public:
static Exception^ NewIsTooLargeCollection()
```

**F#**<br />
``` F#
static member NewIsTooLargeCollection : unit -> Exception 

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a> instance. It will not be `null`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationExceptions">SerializationExceptions Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />