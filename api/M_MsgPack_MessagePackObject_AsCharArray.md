# MessagePackObject.AsCharArray Method 
 

Get underlying value as UTF-16 charcter array.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public char[] AsCharArray()
```

**VB**<br />
``` VB
Public Function AsCharArray As Char()
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObject
Dim returnValue As Char()

returnValue = instance.AsCharArray()
```

**C++**<br />
``` C++
public:
array<wchar_t>^ AsCharArray()
```

**F#**<br />
``` F#
member AsCharArray : unit -> char[] 

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_self">Char</a>[]<br />Underlying string.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObject">MessagePackObject Structure</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />