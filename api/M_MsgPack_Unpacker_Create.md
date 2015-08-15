# Unpacker.Create Method (Stream)
 

Creates the new <a href="T_MsgPack_Unpacker">Unpacker</a> from specified stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public static Unpacker Create(
	Stream stream
)
```

**VB**<br />
``` VB
Public Shared Function Create ( 
	stream As Stream
) As Unpacker
```

**VB Usage**<br />
``` VB Usage
Dim stream As Stream
Dim returnValue As Unpacker

returnValue = Unpacker.Create(stream)
```

**C++**<br />
``` C++
public:
static Unpacker^ Create(
	Stream^ stream
)
```

**F#**<br />
``` F#
static member Create : 
        stream : Stream -> Unpacker 

```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">System.IO.Stream</a><br />The stream to be unpacked. This stream will be closed when <a href="M_MsgPack_Packer_Dispose_1">Dispose(Boolean)</a> is called.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Unpacker">Unpacker</a><br /><a href="T_MsgPack_Unpacker">Unpacker</a> instance.

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="Overload_MsgPack_Unpacker_Create">Create Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />