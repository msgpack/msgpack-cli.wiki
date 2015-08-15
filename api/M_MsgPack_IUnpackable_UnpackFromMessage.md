# IUnpackable.UnpackFromMessage Method 
 

Restore object state from specified <a href="T_MsgPack_Unpacker">Unpacker</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
void UnpackFromMessage(
	Unpacker unpacker
)
```

**VB**<br />
``` VB
Sub UnpackFromMessage ( 
	unpacker As Unpacker
)
```

**VB Usage**<br />
``` VB Usage
Dim instance As IUnpackable
Dim unpacker As Unpacker

instance.UnpackFromMessage(unpacker)
```

**C++**<br />
``` C++
void UnpackFromMessage(
	Unpacker^ unpacker
)
```

**F#**<br />
``` F#
abstract UnpackFromMessage : 
        unpacker : Unpacker -> unit 

```


#### Parameters
&nbsp;<dl><dt>unpacker</dt><dd>Type: <a href="T_MsgPack_Unpacker">MsgPack.Unpacker</a><br /><a href="T_MsgPack_Unpacker">Unpacker</a>.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*unpacker* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_self">SerializationException</a></td><td>Cannot restore state from the stream.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_IUnpackable">IUnpackable Interface</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />