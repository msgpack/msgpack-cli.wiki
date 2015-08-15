# Packer.Create Method (Stream, PackerCompatibilityOptions, Boolean)
 

Create standard Safe <a href="T_MsgPack_Packer">Packer</a> instancde wrapping specified <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> with specified <a href="T_MsgPack_PackerCompatibilityOptions">PackerCompatibilityOptions</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static Packer Create(
	Stream stream,
	PackerCompatibilityOptions compatibilityOptions,
	bool ownsStream
)
```

**VB**<br />
``` VB
Public Shared Function Create ( 
	stream As Stream,
	compatibilityOptions As PackerCompatibilityOptions,
	ownsStream As Boolean
) As Packer
```

**VB Usage**<br />
``` VB Usage
Dim stream As Stream
Dim compatibilityOptions As PackerCompatibilityOptions
Dim ownsStream As Boolean
Dim returnValue As Packer

returnValue = Packer.Create(stream, 
	compatibilityOptions, ownsStream)
```

**C++**<br />
``` C++
public:
static Packer^ Create(
	Stream^ stream, 
	PackerCompatibilityOptions compatibilityOptions, 
	bool ownsStream
)
```

**F#**<br />
``` F#
static member Create : 
        stream : Stream * 
        compatibilityOptions : PackerCompatibilityOptions * 
        ownsStream : bool -> Packer 

```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">System.IO.Stream</a><br /><a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> object.</dd><dt>compatibilityOptions</dt><dd>Type: <a href="T_MsgPack_PackerCompatibilityOptions">MsgPack.PackerCompatibilityOptions</a><br />A <a href="T_MsgPack_PackerCompatibilityOptions">PackerCompatibilityOptions</a> which specifies compatibility options.</dd><dt>ownsStream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">System.Boolean</a><br />`true` to close *stream* when this instance is disposed; `false`, otherwise.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Packer">Packer</a><br />Safe <a href="T_MsgPack_Packer">Packer</a>. This will not be null.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*stream* is null.</td></tr></table>

## Remarks
You can specify any derived <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> class like FileStream, <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_self">MemoryStream</a>, NetworkStream, UnmanagedMemoryStream, or so.

## See Also


#### Reference
<a href="T_MsgPack_Packer">Packer Class</a><br /><a href="Overload_MsgPack_Packer_Create">Create Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />