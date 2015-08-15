# SerializationExceptions.NewIsIncorrectStream Method <strong>This is intended to MsgPack for CLI internal use. Do not use this type from application directly.</strong> Returns new exception to notify that the underlying stream is not correct semantically because failed to unpack items count of array/map.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static Exception NewIsIncorrectStream(
	Exception innerException
)
```

**VB**<br />
``` VB
Public Shared Function NewIsIncorrectStream ( 
	innerException As Exception
) As Exception
```

**VB Usage**<br />
``` VB Usage
Dim innerException As Exception
Dim returnValue As Exception

returnValue = SerializationExceptions.NewIsIncorrectStream(innerException)
```

**C++**<br />
``` C++
public:
static Exception^ NewIsIncorrectStream(
	Exception^ innerException
)
```

**F#**<br />
``` F#
static member NewIsIncorrectStream : 
        innerException : Exception -> Exception 

```


#### Parameters
&nbsp;<dl><dt>innerException</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">System.Exception</a><br />The inner exception for the debug. The value is implementation specific.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a> instance. It will not be `null`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationExceptions">SerializationExceptions Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />