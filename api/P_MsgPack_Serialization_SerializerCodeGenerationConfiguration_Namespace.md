# SerializerCodeGenerationConfiguration.Namespace Property 
 

Gets or sets the namespace of generated classes.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public string Namespace { get; set; }
```

**VB**<br />
``` VB
Public Property Namespace As String
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerCodeGenerationConfiguration
Dim value As String

value = instance.Namespace

instance.Namespace = value
```

**C++**<br />
``` C++
public:
property String^ Namespace {
	String^ get ();
	void set (String^ value);
}
```

**F#**<br />
``` F#
member Namespace : string with get, set

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a><br />The namespace of generated classes. The default is `"MsgPack.Serialization.GeneratedSerializers"`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>Specified value is not valid for namespace.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerCodeGenerationConfiguration">SerializerCodeGenerationConfiguration Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />