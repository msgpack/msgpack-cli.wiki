# EnumMessagePackSerializer(*TEnum*) Constructor 
 

Initializes a new instance of the <a href="T_MsgPack_Serialization_EnumMessagePackSerializer_1">EnumMessagePackSerializer(TEnum)</a> class.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected EnumMessagePackSerializer(
	SerializationContext ownerContext,
	EnumSerializationMethod serializationMethod
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	ownerContext As SerializationContext,
	serializationMethod As EnumSerializationMethod
)
```

**VB Usage**<br />
``` VB Usage
Dim ownerContext As SerializationContext
Dim serializationMethod As EnumSerializationMethod

Dim instance As New EnumMessagePackSerializer(ownerContext, 
	serializationMethod)
```

**C++**<br />
``` C++
protected:
EnumMessagePackSerializer(
	SerializationContext^ ownerContext, 
	EnumSerializationMethod serializationMethod
)
```

**F#**<br />
``` F#
new : 
        ownerContext : SerializationContext * 
        serializationMethod : EnumSerializationMethod -> EnumMessagePackSerializer
```


#### Parameters
&nbsp;<dl><dt>ownerContext</dt><dd>Type: <a href="T_MsgPack_Serialization_SerializationContext">MsgPack.Serialization.SerializationContext</a><br />A <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which owns this serializer.</dd><dt>serializationMethod</dt><dd>Type: <a href="T_MsgPack_Serialization_EnumSerializationMethod">MsgPack.Serialization.EnumSerializationMethod</a><br />The <a href="T_MsgPack_Serialization_EnumSerializationMethod">EnumSerializationMethod</a> which determines serialization form of the enums.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_self">InvalidOperationException</a></td><td>`TEnum` is not enum type.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_EnumMessagePackSerializer_1">EnumMessagePackSerializer(TEnum) Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />