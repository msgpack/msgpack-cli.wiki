# PolymorphismSchema.ForPolymorphicTuple Method 
 

Creates a new instance of the <a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema</a> class for <a href="http://msdn2.microsoft.com/en-us/library/dd387036" target="_self">Tuple</a> object.

**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
public static PolymorphismSchema ForPolymorphicTuple(
	Type targetType,
	PolymorphismSchema[] itemSchemaList
)
```

**VB**<br />
``` VB
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
Public Shared Function ForPolymorphicTuple ( 
	targetType As Type,
	itemSchemaList As PolymorphismSchema()
) As PolymorphismSchema
```

**VB Usage**<br />
``` VB Usage
Dim targetType As Type
Dim itemSchemaList As PolymorphismSchema()
Dim returnValue As PolymorphismSchema

returnValue = PolymorphismSchema.ForPolymorphicTuple(targetType, 
	itemSchemaList)
```

**C++**<br />
``` C++
public:
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
static PolymorphismSchema^ ForPolymorphicTuple(
	Type^ targetType, 
	array<PolymorphismSchema^>^ itemSchemaList
)
```

**F#**<br />
``` F#
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
static member ForPolymorphicTuple : 
        targetType : Type * 
        itemSchemaList : PolymorphismSchema[] -> PolymorphismSchema 

```


#### Parameters
&nbsp;<dl><dt>targetType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_self">System.Type</a><br />The type of the serialization target.</dd><dt>itemSchemaList</dt><dd>Type: <a href="T_MsgPack_Serialization_PolymorphismSchema">MsgPack.Serialization.PolymorphismSchema</a>[]<br />The schema for collection items of the serialization target tuple. `null` or empty indicates all items do not have any polymorphism.</dd></dl>

#### Return Value
Type: <a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema</a><br />A new instance of the <a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema</a> class for <a href="http://msdn2.microsoft.com/en-us/library/dd387036" target="_self">Tuple</a> object.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_self">ArgumentNullException</a></td><td>*targetType* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_self">ArgumentException</a></td><td>A count of *itemSchemaList* does not match for an arity of the tuple type specified as *targetType*.</td></tr></table>

## See Also


#### Reference
<a href="T_MsgPack_Serialization_PolymorphismSchema">PolymorphismSchema Class</a><br /><a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />