# IMessagePackSingleObjectSerializer.PackSingleObject Method 
 

Serialize specified object to the array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
byte[] PackSingleObject(
	Object objectTree
)
```

**VB**<br />
``` VB
Function PackSingleObject ( 
	objectTree As Object
) As Byte()
```

**VB Usage**<br />
``` VB Usage
Dim instance As IMessagePackSingleObjectSerializer
Dim objectTree As Object
Dim returnValue As Byte()

returnValue = instance.PackSingleObject(objectTree)
```

**C++**<br />
``` C++
array<unsigned char>^ PackSingleObject(
	Object^ objectTree
)
```

**F#**<br />
``` F#
abstract PackSingleObject : 
        objectTree : Object -> byte[] 

```


#### Parameters
&nbsp;<dl><dt>objectTree</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />Object to be serialized.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>[]<br />An array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> which stores serialized value.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>*objectTree* is not serializable etc.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_IMessagePackSingleObjectSerializer">IMessagePackSingleObjectSerializer Interface</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />