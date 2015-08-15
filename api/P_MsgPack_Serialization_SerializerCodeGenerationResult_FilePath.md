# SerializerCodeGenerationResult.FilePath Property 
 

Gets the file path which contains generated serializer.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public string FilePath { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property FilePath As String
	Get
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerCodeGenerationResult
Dim value As String

value = instance.FilePath

```

**C++**<br />
``` C++
public:
property String^ FilePath {
	String^ get ();
}
```

**F#**<br />
``` F#
member FilePath : string with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a><br />The file path which contains generated serializer.

## Remarks
If the generation method generates source codes, this property indicates each generated source code file. Else, if the genration method generates an assembly, this property indicates the assembly file. This property will not be `null`, and will be valid file path.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerCodeGenerationResult">SerializerCodeGenerationResult Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />