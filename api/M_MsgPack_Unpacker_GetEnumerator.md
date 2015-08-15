# Unpacker.GetEnumerator Method 
 

Gets <a href="http://msdn2.microsoft.com/en-us/library/78dfe2yb" target="_self">IEnumerator(T)</a> to enumerate <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> from source stream.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public IEnumerator<MessagePackObject> GetEnumerator()
```

**VB**<br />
``` VB
Public Function GetEnumerator As IEnumerator(Of MessagePackObject)
```

**VB Usage**<br />
``` VB Usage
Dim instance As Unpacker
Dim returnValue As IEnumerator(Of MessagePackObject)

returnValue = instance.GetEnumerator()
```

**C++**<br />
``` C++
public:
virtual IEnumerator<MessagePackObject>^ GetEnumerator() sealed
```

**F#**<br />
``` F#
abstract GetEnumerator : unit -> IEnumerator<MessagePackObject> 
override GetEnumerator : unit -> IEnumerator<MessagePackObject> 
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/78dfe2yb" target="_self">IEnumerator</a>(<a href="T_MsgPack_MessagePackObject">MessagePackObject</a>)<br /><a href="http://msdn2.microsoft.com/en-us/library/78dfe2yb" target="_self">IEnumerator(T)</a> to enumerate <a href="T_MsgPack_MessagePackObject">MessagePackObject</a> from source stream.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/s793z9y2" target="_self">IEnumerable(T).GetEnumerator()</a><br />

## See Also


#### Reference
<a href="T_MsgPack_Unpacker">Unpacker Class</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />