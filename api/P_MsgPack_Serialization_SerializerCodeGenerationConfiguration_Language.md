# SerializerCodeGenerationConfiguration.Language Property 
 

Gets or sets the language identifier for code generation.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public string Language { get; set; }
```

**VB**<br />
``` VB
Public Property Language As String
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerCodeGenerationConfiguration
Dim value As String

value = instance.Language

instance.Language = value
```

**C++**<br />
``` C++
public:
property String^ Language {
	String^ get ();
	void set (String^ value);
}
```

**F#**<br />
``` F#
member Language : string with get, set

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a><br />The language identifier for code generation. This value must be registered identifier in CodeDOM configuration. The default is `"C#"`.

## Remarks
This value will be passed as-is for an underlying code dom provider.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerCodeGenerationConfiguration">SerializerCodeGenerationConfiguration Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />