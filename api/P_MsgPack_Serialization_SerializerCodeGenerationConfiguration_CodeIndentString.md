# SerializerCodeGenerationConfiguration.CodeIndentString Property 
 

Gets or sets the indentation string for code generation.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public string CodeIndentString { get; set; }
```

**VB**<br />
``` VB
Public Property CodeIndentString As String
	Get
	Set
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerCodeGenerationConfiguration
Dim value As String

value = instance.CodeIndentString

instance.CodeIndentString = value
```

**C++**<br />
``` C++
public:
property String^ CodeIndentString {
	String^ get ();
	void set (String^ value);
}
```

**F#**<br />
``` F#
member CodeIndentString : string with get, set

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a><br />The indentation string for code generation. The default is `" "`(4 U+0020 chars).

## Remarks
This value will be passed as-is for an underlying code dom provider.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerCodeGenerationConfiguration">SerializerCodeGenerationConfiguration Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />