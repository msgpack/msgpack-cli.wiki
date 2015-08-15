# SerializationExceptions.NewMissingItem Method <strong>This is intended to MsgPack for CLI internal use. Do not use this type from application directly.</strong> Returns new exception to notify that item is not found on the unpacking stream.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static Exception NewMissingItem(
	int index
)
```

**VB**<br />
``` VB
Public Shared Function NewMissingItem ( 
	index As Integer
) As Exception
```

**VB Usage**<br />
``` VB Usage
Dim index As Integer
Dim returnValue As Exception

returnValue = SerializationExceptions.NewMissingItem(index)
```

**C++**<br />
``` C++
public:
static Exception^ NewMissingItem(
	int index
)
```

**F#**<br />
``` F#
static member NewMissingItem : 
        index : int -> Exception 

```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />The index to be unpacking.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a> instance. It will not be `null`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationExceptions">SerializationExceptions Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />