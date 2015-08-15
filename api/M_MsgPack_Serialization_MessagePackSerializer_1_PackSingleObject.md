# MessagePackSerializer(*T*).PackSingleObject Method 
 

Serializes specified object to the array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public byte[] PackSingleObject(
	T objectTree
)
```

**VB**<br />
``` VB
Public Function PackSingleObject ( 
	objectTree As T
) As Byte()
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackSerializer
Dim objectTree As T
Dim returnValue As Byte()

returnValue = instance.PackSingleObject(objectTree)
```

**C++**<br />
``` C++
public:
array<unsigned char>^ PackSingleObject(
	T objectTree
)
```

**F#**<br />
``` F#
member PackSingleObject : 
        objectTree : 'T -> byte[] 

```


#### Parameters
&nbsp;<dl><dt>objectTree</dt><dd>Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">*T*</a><br />Object to be serialized.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>[]<br />An array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> which stores serialized value.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>*T* is not serializable etc.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T) Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />