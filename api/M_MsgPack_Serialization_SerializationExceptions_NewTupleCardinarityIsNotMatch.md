# SerializationExceptions.NewTupleCardinarityIsNotMatch Method <strong>This is intended to MsgPack for CLI internal use. Do not use this type from application directly.</strong> Returns new exception to notify that the array length does not match to expected tuple cardinality.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static Exception NewTupleCardinarityIsNotMatch(
	int expectedTupleCardinality,
	int actualArrayLength
)
```

**VB**<br />
``` VB
Public Shared Function NewTupleCardinarityIsNotMatch ( 
	expectedTupleCardinality As Integer,
	actualArrayLength As Integer
) As Exception
```

**VB Usage**<br />
``` VB Usage
Dim expectedTupleCardinality As Integer
Dim actualArrayLength As Integer
Dim returnValue As Exception

returnValue = SerializationExceptions.NewTupleCardinarityIsNotMatch(expectedTupleCardinality, 
	actualArrayLength)
```

**C++**<br />
``` C++
public:
static Exception^ NewTupleCardinarityIsNotMatch(
	int expectedTupleCardinality, 
	int actualArrayLength
)
```

**F#**<br />
``` F#
static member NewTupleCardinarityIsNotMatch : 
        expectedTupleCardinality : int * 
        actualArrayLength : int -> Exception 

```


#### Parameters
&nbsp;<dl><dt>expectedTupleCardinality</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />The expected cardinality of the tuple.</dd><dt>actualArrayLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />The actual serialized array length.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_self">Exception</a> instance. It will not be `null`.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationExceptions">SerializationExceptions Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />