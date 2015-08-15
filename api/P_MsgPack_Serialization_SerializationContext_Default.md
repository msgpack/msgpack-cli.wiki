# SerializationContext.Default Property 
 

Gets or sets the default instance.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static SerializationContext Default { get; set; }
```

**VB**<br />
``` VB
Public Shared Property Default As SerializationContext
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim value As SerializationContext

value = SerializationContext.Default

SerializationContext.Default = value
```

**C++**<br />
``` C++
public:
static property SerializationContext^ Default {
	SerializationContext^ get ();
	void set (SerializationContext^ value);
}
```

**F#**<br />
``` F#
static member Default : SerializationContext with get, set

```


#### Property Value
Type: <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a><br />The default <a href="T_MsgPack_Serialization_SerializationContext">SerializationContext</a> instance.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>The setting value is `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializationContext">SerializationContext Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />