# SerializationExceptions.NewMissingProperty Method <strong>This is intended to MsgPack for CLI internal use. Do not use this type from application directly.</strong> Returns new exception to notify that required field is not found on the unpacking stream.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static Exception NewMissingProperty(
	string name
)
```

**VB**<br />
``` VB
Public Shared Function NewMissingProperty ( 
	name As String
) As Exception
```

**VB Usage**<br />
``` VB Usage
Dim name As String
Dim returnValue As Exception

returnValue = SerializationExceptions.NewMissingProperty(name)
```

**C++**<br />
``` C++
public:
static Exception^ NewMissingProperty(
	String^ name
)
```

**F#**<br />
``` F#
static member NewMissingProperty : 
        name : string -> Exception 

```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">System.String</a><br />The name of the property.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a> instance. It will not be `null`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationExceptions">SerializationExceptions Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />