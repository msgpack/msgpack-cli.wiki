# DateTimeMessagePackSerializerHelpers.DetermineDateTimeConversionMethod Method 
 

Determines <a href="T_MsgPack_Serialization_DateTimeConversionMethod">DateTimeConversionMethod</a> for the target.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
public static DateTimeConversionMethod DetermineDateTimeConversionMethod(
	SerializationContext context,
	DateTimeMemberConversionMethod dateTimeMemberConversionMethod
)
```

**VB**<br />
``` VB
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
Public Shared Function DetermineDateTimeConversionMethod ( 
	context As SerializationContext,
	dateTimeMemberConversionMethod As DateTimeMemberConversionMethod
) As DateTimeConversionMethod
```

**VB Usage**<br />
``` VB Usage
Dim context As SerializationContext
Dim dateTimeMemberConversionMethod As DateTimeMemberConversionMethod
Dim returnValue As DateTimeConversionMethod

returnValue = DateTimeMessagePackSerializerHelpers.DetermineDateTimeConversionMethod(context, 
	dateTimeMemberConversionMethod)
```

**C++**<br />
``` C++
public:
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
static DateTimeConversionMethod DetermineDateTimeConversionMethod(
	SerializationContext^ context, 
	DateTimeMemberConversionMethod dateTimeMemberConversionMethod
)
```

**F#**<br />
``` F#
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
static member DetermineDateTimeConversionMethod : 
        context : SerializationContext * 
        dateTimeMemberConversionMethod : DateTimeMemberConversionMethod -> DateTimeConversionMethod 

```


#### Parameters
&nbsp;<dl><dt>context</dt><dd>Type: <a href="T_MsgPack_Serialization_SerializationContext">MsgPack.Serialization.SerializationContext</a><br />Context information.</dd><dt>dateTimeMemberConversionMethod</dt><dd>Type: <a href="T_MsgPack_Serialization_DateTimeMemberConversionMethod">MsgPack.Serialization.DateTimeMemberConversionMethod</a><br />The method argued by the member.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_DateTimeConversionMethod">DateTimeConversionMethod</a><br />Determined <a href="T_MsgPack_Serialization_DateTimeConversionMethod">DateTimeConversionMethod</a> for the target.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*context* is `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_DateTimeMessagePackSerializerHelpers">DateTimeMessagePackSerializerHelpers Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />