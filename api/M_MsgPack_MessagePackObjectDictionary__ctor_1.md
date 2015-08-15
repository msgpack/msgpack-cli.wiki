# MessagePackObjectDictionary Constructor (IDictionary(MessagePackObject, MessagePackObject))
 

Initializes a new instance of the <a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary</a> class.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public MessagePackObjectDictionary(
	IDictionary<MessagePackObject, MessagePackObject> dictionary
)
```

**VB**<br />
``` VB
Public Sub New ( 
	dictionary As IDictionary(Of MessagePackObject, MessagePackObject)
)
```

**VB Usage**<br />
``` VB Usage
Dim dictionary As IDictionary(Of MessagePackObject, MessagePackObject)

Dim instance As New MessagePackObjectDictionary(dictionary)
```

**C++**<br />
``` C++
public:
MessagePackObjectDictionary(
	IDictionary<MessagePackObject, MessagePackObject>^ dictionary
)
```

**F#**<br />
``` F#
new : 
        dictionary : IDictionary<MessagePackObject, MessagePackObject> -> MessagePackObjectDictionary
```


#### Parameters
&nbsp;<dl><dt>dictionary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_self">System.Collections.Generic.IDictionary</a>(<a href="T_MsgPack_MessagePackObject">MessagePackObject</a>, <a href="T_MsgPack_MessagePackObject">MessagePackObject</a>)<br />The dictionary to be copied from.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*dictionary* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>Failed to copy from *dictionary*.</td></tr></table>

## Remarks
This constructor takes <em>O(N)</em> time, <em>N</em> is Count of *dictionary*. Initial capacity will be Count of *dictionary*.

## See Also


#### Reference
<a href="T_MsgPack_MessagePackObjectDictionary">MessagePackObjectDictionary Class</a><br /><a href="Overload_MsgPack_MessagePackObjectDictionary__ctor">MessagePackObjectDictionary Overload</a><br /><a href="N_MsgPack">MsgPack Namespace</a><br />