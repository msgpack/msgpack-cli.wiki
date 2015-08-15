# MessagePackObjectDictionary.Clear Method 
 

Removes all items from the <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a>.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public void Clear()
```

**VB**<br />
``` VB
Public Sub Clear
```

**VB Usage**<br />
``` VB Usage
Dim instance As MessagePackObjectDictionary

instance.Clear()
```

**C++**<br />
``` C++
public:
virtual void Clear() sealed
```

**F#**<br />
``` F#
abstract Clear : unit -> unit 
override Clear : unit -> unit 
```


#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/5axy4fbh" target="_self">ICollection(T).Clear()</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ac8h88b7" target="_self">IDictionary.Clear()</a><br />

## Remarks
This method approaches an O(<em>N</em>) operation, where <em>N</em> is <a href="P_MsgPack_MessagePackObjectDictionary_Count">Count</a>.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />