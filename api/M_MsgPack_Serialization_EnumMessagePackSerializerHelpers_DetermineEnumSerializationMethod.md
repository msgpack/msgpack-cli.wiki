# EnumMessagePackSerializerHelpers.DetermineEnumSerializationMethod Method 
 

Determines <a href="T_MsgPack_Serialization_EnumSerializationMethod">EnumSerializationMethod</a> for the target.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static EnumSerializationMethod DetermineEnumSerializationMethod(
	SerializationContext context,
	Type enumType,
	EnumMemberSerializationMethod enumMemberSerializationMethod
)
```

**VB**<br />
``` VB
Public Shared Function DetermineEnumSerializationMethod ( 
	context As SerializationContext,
	enumType As Type,
	enumMemberSerializationMethod As EnumMemberSerializationMethod
) As EnumSerializationMethod
```

**VB Usage**<br />
``` VB Usage
Dim context As SerializationContext
Dim enumType As Type
Dim enumMemberSerializationMethod As EnumMemberSerializationMethod
Dim returnValue As EnumSerializationMethod

returnValue = EnumMessagePackSerializerHelpers.DetermineEnumSerializationMethod(context, 
	enumType, enumMemberSerializationMethod)
```

**C++**<br />
``` C++
public:
static EnumSerializationMethod DetermineEnumSerializationMethod(
	SerializationContext^ context, 
	Type^ enumType, 
	EnumMemberSerializationMethod enumMemberSerializationMethod
)
```

**F#**<br />
``` F#
static member DetermineEnumSerializationMethod : 
        context : SerializationContext * 
        enumType : Type * 
        enumMemberSerializationMethod : EnumMemberSerializationMethod -> EnumSerializationMethod 

```


#### Parameters
&nbsp;<dl><dt>context</dt><dd>Type: <a href="T_MsgPack_Serialization_SerializationContext">MsgPack.Serialization.SerializationContext</a><br />Context information.</dd><dt>enumType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />The target enum type.</dd><dt>enumMemberSerializationMethod</dt><dd>Type: <a href="T_MsgPack_Serialization_EnumMemberSerializationMethod">MsgPack.Serialization.EnumMemberSerializationMethod</a><br />The method argued by the member.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_EnumSerializationMethod">EnumSerializationMethod</a><br />Determined <a href="T_MsgPack_Serialization_EnumSerializationMethod">EnumSerializationMethod</a> for the target.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*context* is `null`. Or *enumType* is `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_EnumMessagePackSerializerHelpers">EnumMessagePackSerializerHelpers Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />