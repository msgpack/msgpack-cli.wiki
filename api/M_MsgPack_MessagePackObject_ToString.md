# MessagePackObject.ToString Method 
 

Returns a string that represents the current object.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public override string ToString()
```

**VB**<br />
``` VB
Public Overrides Function ToString As String
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObject
Dim returnValue As String

returnValue = instance.ToString()
```

**C++**<br />
``` C++
public:
virtual String^ ToString() override
```

**F#**<br />
``` F#
abstract ToString : unit -> string 
override ToString : unit -> string 
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a><br />A string that represents the current object.

## Remarks
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>DO NOT use this value programmically. The purpose of this method is informational, so format of this value subject to change.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />