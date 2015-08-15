# SerializerRepository Constructor (SerializerRepository)
 

Initializes a new instance of the <a href="T_MsgPack_Serialization_SerializerRepository">SerializerRepository</a> class which has copied serializers.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public SerializerRepository(
	SerializerRepository copiedFrom
)
```

**VB**<br />
``` VB
Public Sub New ( 
	copiedFrom As SerializerRepository
)
```

**VB Usage**<br />
``` VB Usage
Dim copiedFrom As SerializerRepository

Dim instance As New SerializerRepository(copiedFrom)
```

**C++**<br />
``` C++
public:
SerializerRepository(
	SerializerRepository^ copiedFrom
)
```

**F#**<br />
``` F#
new : 
        copiedFrom : SerializerRepository -> SerializerRepository
```


#### Parameters
&nbsp;<dl><dt>copiedFrom</dt><dd>Type: <a href="T_MsgPack_Serialization_SerializerRepository">MsgPack.Serialization.SerializerRepository</a><br />The repository which will be copied its contents.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*copiedFrom* is `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_SerializerRepository">SerializerRepository Class</a><br /><a href="Overload_MsgPack_Serialization_SerializerRepository__ctor">SerializerRepository Overload</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />