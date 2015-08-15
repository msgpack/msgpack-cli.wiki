# SerializationContext.CreateClassicContext Method 
 

Creates a new <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which is configured as same as 0.5.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static SerializationContext CreateClassicContext()
```

**VB**<br />
``` VB
Public Shared Function CreateClassicContext As SerializationContext
```

**VB Usage**<br />
``` VB Usage
Dim returnValue As SerializationContext

returnValue = SerializationContext.CreateClassicContext()
```

**C++**<br />
``` C++
public:
static SerializationContext^ CreateClassicContext()
```

**F#**<br />
``` F#
static member CreateClassicContext : unit -> SerializationContext 

```


#### Return Value
Type: <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a><br />A new <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which is configured as same as 0.5.

## Remarks
There are breaking changes of <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> properties to improve API usability and to prevent accidental failure. This method returns a <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> which configured as classic style settings as follows:
&nbsp;<table><tr><th /><th>Default (as of 0.6)</th><th>Classic (before 0.6)</th></tr><tr><td>Packed object members order (if members are not marked with <a href="T_MsgPack_Serialization_MessagePackMemberAttribute">MessagePackMemberAttribute</a> nor `System.Runtime.Serialization.DataMemberAttribute` and serializer uses Array)</td><td>As declared (metadata table order)</td><td>As lexicographical</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_self">DateTime</a> value</td><td>Native representation (100-nano ticks, preserving <a href="http://msdn2.microsoft.com/en-us/library/shx7s921" target="_self">DateTimeKind</a>.)</td><td>UTC, milliseconds Unix epoc.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationContext">SerializationContext Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />