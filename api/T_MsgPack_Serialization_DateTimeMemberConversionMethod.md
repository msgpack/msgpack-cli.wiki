# DateTimeMemberConversionMethod Enumeration
 

Defines behavior of built-in serializers to conversion of <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_self">DateTime</a> value for specific member.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public enum DateTimeMemberConversionMethod
```

**VB**<br />
``` VB
Public Enumeration DateTimeMemberConversionMethod
```

**VB Usage**<br />
``` VB Usage
Dim instance As DateTimeMemberConversionMethod
```

**C++**<br />
``` C++
public enum class DateTimeMemberConversionMethod
```

**F#**<br />
``` F#
type DateTimeMemberConversionMethod
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MsgPack.Serialization.DateTimeMemberConversionMethod.Default">**Default**</td><td>0</td><td>Uses systems default <a href="T_MsgPack_Serialization_DateTimeConversionMethod">DateTimeConversionMethod</a> value.</td></tr><tr><td /><td target="F:MsgPack.Serialization.DateTimeMemberConversionMethod.Native">**Native**</td><td>1</td><td>Uses <a href="http://msdn2.microsoft.com/en-us/library/5b80bz3y" target="_self">Ticks</a> context, that is, Gregorian 0000-01-01 based, 100 nano seconds resolution. This value also preserves <a href="http://msdn2.microsoft.com/en-us/library/shx7s921" target="_self">DateTimeKind</a>.</td></tr><tr><td /><td target="F:MsgPack.Serialization.DateTimeMemberConversionMethod.UnixEpoc">**UnixEpoc**</td><td>2</td><td>Uses Unix epoc context, that is, Gregirian 1970-01-01 based, milliseconds resolution.</td></tr></table>

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />