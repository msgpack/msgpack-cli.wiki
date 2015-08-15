# EnumMessagePackSerializer(*TEnum*).UnpackFromUnderlyingValue Method 
 

Unpacks enum value from underlying integral value.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
protected abstract TEnum UnpackFromUnderlyingValue(
	MessagePackObject messagePackObject
)
```

**VB**<br />
``` VB
Protected MustOverride Function UnpackFromUnderlyingValue ( 
	messagePackObject As MessagePackObject
) As TEnum
```

**VB Usage**<br />
``` VB Usage
Dim messagePackObject As MessagePackObject
Dim returnValue As TEnum

returnValue = Me.UnpackFromUnderlyingValue(messagePackObject)
```

**C++**<br />
``` C++
protected:
virtual TEnum UnpackFromUnderlyingValue(
	MessagePackObject messagePackObject
) abstract
```

**F#**<br />
``` F#
abstract UnpackFromUnderlyingValue : 
        messagePackObject : MessagePackObject -> 'TEnum 

```


#### Parameters
&nbsp;<dl><dt>messagePackObject</dt><dd>Type: <a href="T_MsgPack_MessagePackObject">MsgPack.MessagePackObject</a><br />The message pack object which represents some integral value.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_EnumMessagePackSerializer_1">*TEnum*</a><br />An enum value.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>The type of integral value is not compatible with underlying type of the enum.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_EnumMessagePackSerializer_1">EnumMessagePackSerializer(TEnum) Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />