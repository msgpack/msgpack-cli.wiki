# UnpackingStream.Read Method 
 

Reads a sequence of bytes from the current stream and advances the position within the stream by the number of bytes read.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public override sealed int Read(
	byte[] buffer,
	int offset,
	int count
)
```

**VB**<br />
``` VB
Public Overrides NotOverridable Function Read ( 
	buffer As Byte(),
	offset As Integer,
	count As Integer
) As Integer
```

**VB Usage**<br />
``` VB Usage
Dim instance As UnpackingStream
Dim buffer As Byte()
Dim offset As Integer
Dim count As Integer
Dim returnValue As Integer

returnValue = instance.Read(buffer, offset, 
	count)
```

**C++**<br />
``` C++
public:
virtual int Read(
	array<unsigned char>^ buffer, 
	int offset, 
	int count
) override sealed
```

**F#**<br />
``` F#
abstract Read : 
        buffer : byte[] * 
        offset : int * 
        count : int -> int 
override Read : 
        buffer : byte[] * 
        offset : int * 
        count : int -> int 
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">System.Byte</a>[]<br />An array of bytes. When this method returns, the buffer contains the specified byte array with the values between *offset* and ( *offset* + *count* - 1) replaced by the bytes read from the current source.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />The zero-based byte offset in *buffer* at which to begin storing the data read from the current stream.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">System.Int32</a><br />The maximum number of bytes to be read from the current stream.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_self">Int32</a><br />The total number of bytes read into the buffer. This can be less than the number of bytes requested if that many bytes are not currently available, or zero (0) if the end of the stream has been reached.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>The sum of *offset* and *count* is larger than the buffer length.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*buffer* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_self">ArgumentOutOfRangeException</a></td><td>*offset* or *count* is negative.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_self">IOException</a></td><td>An I/O error occurs.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_self">ObjectDisposedException</a></td><td>Methods were called after the stream was closed.</td></tr></table>

## Remarks
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>Arguments might be passed to the underlying <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> without any validation.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_UnpackingStream">UnpackingStream Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />