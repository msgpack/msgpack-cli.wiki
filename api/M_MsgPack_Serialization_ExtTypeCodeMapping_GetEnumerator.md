# ExtTypeCodeMapping.GetEnumerator Method 
 

Returns an enumerator that iterates through the collection.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public IEnumerator<KeyValuePair<string, byte>> GetEnumerator()
```

**VB**<br />
``` VB
Public Function GetEnumerator As IEnumerator(Of KeyValuePair(Of String, Byte))
```

**VB Usage**<br />
``` VB Usage
Dim instance As ExtTypeCodeMapping
Dim returnValue As IEnumerator(Of KeyValuePair(Of String, Byte))

returnValue = instance.GetEnumerator()
```

**C++**<br />
``` C++
public:
virtual IEnumerator<KeyValuePair<String^, unsigned char>>^ GetEnumerator() sealed
```

**F#**<br />
``` F#
abstract GetEnumerator : unit -> IEnumerator<KeyValuePair<string, byte>> 
override GetEnumerator : unit -> IEnumerator<KeyValuePair<string, byte>> 
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/78dfe2yb" target="_self">IEnumerator</a>(<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_self">KeyValuePair</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_self">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_self">Byte</a>))<br />A <a href="http://msdn2.microsoft.com/en-us/library/78dfe2yb" target="_self">IEnumerator(T)</a> that can be used to iterate through the collection.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/s793z9y2" target="_self">IEnumerable(T).GetEnumerator()</a><br />

## Remarks
This method causes internal collection copying, so this makes O(n) time.

## See Also


#### Reference
<a href="T_MsgPack_Serialization_ExtTypeCodeMapping">ExtTypeCodeMapping Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />