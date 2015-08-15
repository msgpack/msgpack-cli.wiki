# MessagePackSerializer(*T*).UnpackSingleObject Method 
 

Deserializes a single object from the array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> which contains a serialized object.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public T UnpackSingleObject(
	byte[] buffer
)
```

**VB**<br />
``` VB
Public Function UnpackSingleObject ( 
	buffer As Byte()
) As T
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackSerializer
Dim buffer As Byte()
Dim returnValue As T

returnValue = instance.UnpackSingleObject(buffer)
```

**C++**<br />
``` C++
public:
T UnpackSingleObject(
	array<unsigned char>^ buffer
)
```

**F#**<br />
``` F#
member UnpackSingleObject : 
        buffer : byte[] -> 'T 

```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a>[]<br />An array of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a> serialized value to be stored.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_MessagePackSerializer_1">*T*</a><br />A bytes of serialized binary.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*buffer* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Failed to deserialize object due to invalid unpacker state, stream content, or so.</td></tr><tr><td><a href="T_MsgPack_MessageTypeException">MessageTypeException</a></td><td>Failed to deserialize object due to invalid unpacker state, stream content, or so.</td></tr><tr><td><a href="T_MsgPack_InvalidMessagePackStreamException">InvalidMessagePackStreamException</a></td><td>Failed to deserialize object due to invalid unpacker state, stream content, or so.</td></tr></table>

## Remarks

This method assumes that *buffer* contains single serialized object dedicatedly, so this method does not return any information related to actual consumed bytes.

This method is a counter part of <a href="M_MsgPack_Serialization_MessagePackSerializer_1_PackSingleObject">PackSingleObject(T)</a>.


## See Also


#### Reference
<a href="T_MsgPack_Serialization_MessagePackSerializer_1">MessagePackSerializer(T) Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />