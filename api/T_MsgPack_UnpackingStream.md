# UnpackingStream Class
 

Represents raw binary as read only <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_self">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">System.IO.Stream</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MsgPack.UnpackingStream<br />
**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public abstract class UnpackingStream : Stream
```

**VB**<br />
``` VB
Public MustInherit Class UnpackingStream
	Inherits Stream
```

**VB Usage**<br />
``` VB Usage
Dim instance As UnpackingStream
```

**C++**<br />
``` C++
public ref class UnpackingStream abstract : public Stream
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type UnpackingStream =  
    class
        inherit Stream
    end
```

The UnpackingStream type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_UnpackingStream_CanRead">CanRead</a></td><td>
Gets a value indicating whether the current stream supports reading.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/0cde30tt" target="_self">Stream.CanRead</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_UnpackingStream_CanTimeout">CanTimeout</a></td><td>
Gets a value that determines whether the current stream can time out.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/e1393y88" target="_self">Stream.CanTimeout</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_UnpackingStream_CanWrite">CanWrite</a></td><td>
Gets a value indicating whether the current stream supports writing.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/a83yafhb" target="_self">Stream.CanWrite</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_UnpackingStream_Length">Length</a></td><td>
Gets the length in bytes of the stream.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/s11f0b46" target="_self">Stream.Length</a>.)</td></tr></table>&nbsp;
<a href="#unpackingstream-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_UnpackingStream_Flush">Flush</a></td><td>
Overrides [M:Stream.Flush()] so that no action is performed.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ke2cwez4" target="_self">Stream.Flush()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_UnpackingStream_Read">Read</a></td><td>
Reads a sequence of bytes from the current stream and advances the position within the stream by the number of bytes read.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/29tb55d8" target="_self">Stream.Read(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_UnpackingStream_SetLength">SetLength</a></td><td>
Throws <a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_self">NotSupportedException</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7c2w1ac6" target="_self">Stream.SetLength(Int64)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_UnpackingStream_Write">Write</a></td><td>
Throws <a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_self">NotSupportedException</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/xsfehx6h" target="_self">Stream.Write(Byte[], Int32, Int32)</a>.)</td></tr></table>&nbsp;
<a href="#unpackingstream-class">Back to Top</a>

## Remarks

This object behaves as wrapper of the underlying <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> which contains message pack encoded byte array. But, this object does not own the stream, so that stream is not closed when this stream is closed.

The value of CanSeek(), timeout, and async API depends on the underlying stream.


## See Also


#### Reference
<a href="N_MsgPack">MsgPack Namespace</a><br />