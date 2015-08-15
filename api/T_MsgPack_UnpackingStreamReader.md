# UnpackingStreamReader Class
 

Implements <a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_self">TextReader</a> which reads raw binary <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_self">Stream</a> with specific <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_self">Encoding</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_self">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_self">System.IO.TextReader</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/6aetdk20" target="_self">System.IO.StreamReader</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MsgPack.UnpackingStreamReader<br />
**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public abstract class UnpackingStreamReader : StreamReader
```

**VB**<br />
``` VB
Public MustInherit Class UnpackingStreamReader
	Inherits StreamReader
```

**VB Usage**<br />
``` VB Usage
Dim instance As UnpackingStreamReader
```

**C++**<br />
``` C++
public ref class UnpackingStreamReader abstract : public StreamReader
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type UnpackingStreamReader =  
    class
        inherit StreamReader
    end
```

The UnpackingStreamReader type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_UnpackingStreamReader_ByteLength">ByteLength</a></td><td>
Gets the length of the underlying raw binary length.</td></tr></table>&nbsp;
<a href="#unpackingstreamreader-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack">MsgPack Namespace</a><br />