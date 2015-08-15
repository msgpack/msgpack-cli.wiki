# Unpacker.Create Method (Stream, Boolean)
 

Creates the new <a href="T_MsgPack_Unpacker">Unpacker</a> from specified stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static Unpacker Create(
	Stream stream,
	bool ownsStream
)
```

**VB**<br />
``` VB
Public Shared Function Create ( 
	stream As Stream,
	ownsStream As Boolean
) As Unpacker
```

**VB Usage**<br />
``` VB Usage
Dim stream As Stream
Dim ownsStream As Boolean
Dim returnValue As Unpacker

returnValue = Unpacker.Create(stream, 
	ownsStream)
```

**C++**<br />
``` C++
public:
static Unpacker^ Create(
	Stream^ stream, 
	bool ownsStream
)
```

**F#**<br />
``` F#
static member Create : 
        stream : Stream * 
        ownsStream : bool -> Unpacker 

```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">System.IO.Stream</a><br />The stream to be unpacked.</dd><dt>ownsStream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_self">System.Boolean</a><br />`true` to close *stream* when this instance is disposed; `false`, otherwise.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Unpacker">Unpacker</a><br /><a href="T_MsgPack_Unpacker">Unpacker</a> instance.

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="Overload_MsgPack_Unpacker_Create">Create Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />