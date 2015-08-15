# SerializerAssemblyGenerationConfiguration.OutputDirectory Property 
 

Gets or sets the output directory for generated source codes.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public string OutputDirectory { get; set; }
```

**VB**<br />
``` VB
Public Property OutputDirectory As String
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerAssemblyGenerationConfiguration
Dim value As String

value = instance.OutputDirectory

instance.OutputDirectory = value
```

**C++**<br />
``` C++
public:
virtual property String^ OutputDirectory {
	String^ get () sealed;
	void set (String^ value) sealed;
}
```

**F#**<br />
``` F#
abstract OutputDirectory : string with get, set
override OutputDirectory : string with get, set
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a><br />The output directory for generated source codes. The default is current directory.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>The specified value is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>The specified value is empty or too long.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_self">NotSupportedException</a></td><td>The specified path format is not supported.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerAssemblyGenerationConfiguration">SerializerAssemblyGenerationConfiguration Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />