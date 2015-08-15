# SerializerGenerator.GenerateAssemblyFile Method (String)
 

**Note: This API is now obsolete.**

Generates the serializer assembly and save it to specified directory.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use static GenerateAssembly method instead.")]
public void GenerateAssemblyFile(
	string directory
)
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use static GenerateAssembly method instead.")>
Public Sub GenerateAssemblyFile ( 
	directory As String
)
```

**VB Usage**<br />
``` VB Usage
Dim instance As SerializerGenerator
Dim directory As String

instance.GenerateAssemblyFile(directory)
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"Use static GenerateAssembly method instead.")]
void GenerateAssemblyFile(
	String^ directory
)
```

**F#**<br />
``` F#
[<ObsoleteAttribute("Use static GenerateAssembly method instead.")>]
member GenerateAssemblyFile : 
        directory : string -> unit 

```


#### Parameters
&nbsp;<dl><dt>directory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">System.String</a><br />The path of directory where newly generated assembly file will be located. If the directory does not exist, then it will be created.</dd></dl>

#### Return Value
Type: <br />The path of generated files.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*directory* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>*directory* is not valid.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/0za1eh22" target="_self">PathTooLongException</a></td><td>*directory* is too long.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/df5tffh6" target="_self">DirectoryNotFoundException</a></td><td>*directory* is existent file.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/f2y9aa54" target="_self">UnauthorizedAccessException</a></td><td>Cannot create specified directory for access control of file system.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_self">IOException</a></td><td>Some I/O error is occurred on creating directory or saving assembly file.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerGenerator">SerializerGenerator Class</a><br /><a href="Overload_MsgPack_Serialization_SerializerGenerator_GenerateAssemblyFile">GenerateAssemblyFile Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />