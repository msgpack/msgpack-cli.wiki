# SerializationExceptions.NewUnexpectedArrayLength Method <strong>This is intended to MsgPack for CLI internal use. Do not use this type from application directly.</strong> Returns new exception to notify that the unpacking array size is not expected length.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static Exception NewUnexpectedArrayLength(
	int expectedLength,
	int actualLength
)
```

**VB**<br />
``` VB
Public Shared Function NewUnexpectedArrayLength ( 
	expectedLength As Integer,
	actualLength As Integer
) As Exception
```

**VB Usage**<br />
``` VB Usage
Dim expectedLength As Integer
Dim actualLength As Integer
Dim returnValue As Exception

returnValue = SerializationExceptions.NewUnexpectedArrayLength(expectedLength, 
	actualLength)
```

**C++**<br />
``` C++
public:
static Exception^ NewUnexpectedArrayLength(
	int expectedLength, 
	int actualLength
)
```

**F#**<br />
``` F#
static member NewUnexpectedArrayLength : 
        expectedLength : int * 
        actualLength : int -> Exception 

```


#### Parameters
&nbsp;<dl><dt>expectedLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />Expected, required for deserialization array length.</dd><dt>actualLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />Actual array length.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a> instance. It will not be `null`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationExceptions">SerializationExceptions Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />