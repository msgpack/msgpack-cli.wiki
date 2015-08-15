# PolymorphismSchema Class<strong>This is intened to MsgPack for CLI internal use. Do not use this type from application directly.</strong>

A provider parameter to support polymorphism.



## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_self">System.Object</a><br />&nbsp;&nbsp;MsgPack.Serialization.PolymorphismSchema<br />
**Namespace:**&nbsp;<a href="N_MsgPack_Serialization">MsgPack.Serialization</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
public sealed class PolymorphismSchema
```

**VB**<br />
``` VB
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
Public NotInheritable Class PolymorphismSchema
```

**VB Usage**<br />
``` VB Usage
Dim instance As PolymorphismSchema
```

**C++**<br />
``` C++
[EditorBrowsableAttribute(EditorBrowsableState::Never)]
public ref class PolymorphismSchema sealed
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
type PolymorphismSchema =  class end
```

The PolymorphismSchema type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_PolymorphismSchema_ForContextSpecifiedCollection">ForContextSpecifiedCollection</a></td><td>
Creates a new instance of the PolymorphismSchema class for collection object which uses declared type or context specified concrete type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_PolymorphismSchema_ForContextSpecifiedDictionary">ForContextSpecifiedDictionary</a></td><td>
Creates a new instance of the PolymorphismSchema class for dictionary object which uses declared type or context specified concrete type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_PolymorphismSchema_ForPolymorphicCollection">ForPolymorphicCollection(Type, PolymorphismSchema)</a></td><td>
Creates a new instance of the PolymorphismSchema class for collection object which uses type embedding based polymorphism.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_PolymorphismSchema_ForPolymorphicCollection_1">ForPolymorphicCollection(Type, IDictionary(String, Type), PolymorphismSchema)</a></td><td>
Creates a new instance of the PolymorphismSchema class for collection object which uses ext-type code mapping based polymorphism.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_PolymorphismSchema_ForPolymorphicDictionary">ForPolymorphicDictionary(Type, PolymorphismSchema, PolymorphismSchema)</a></td><td>
Creates a new instance of the PolymorphismSchema class for dictionary object which uses type embedding based polymorphism.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_PolymorphismSchema_ForPolymorphicDictionary_1">ForPolymorphicDictionary(Type, IDictionary(String, Type), PolymorphismSchema, PolymorphismSchema)</a></td><td>
Creates a new instance of the PolymorphismSchema class for dictionary object which uses ext-type code mapping based polymorphism.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_PolymorphismSchema_ForPolymorphicObject">ForPolymorphicObject(Type)</a></td><td>
Creates a new instance of the PolymorphismSchema class for non-collection object which uses type embedding based polymorphism.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_PolymorphismSchema_ForPolymorphicObject_1">ForPolymorphicObject(Type, IDictionary(String, Type))</a></td><td>
Creates a new instance of the PolymorphismSchema class for non-collection object which uses ext-type code mapping based polymorphism.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_Serialization_PolymorphismSchema_ForPolymorphicTuple">ForPolymorphicTuple</a></td><td>
Creates a new instance of the PolymorphismSchema class for <a href="http://msdn2.microsoft.com/en-us/library/dd387036" target="_self">Tuple</a> object.</td></tr></table>&nbsp;
<a href="#polymorphismschema-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack_Serialization">MsgPack.Serialization Namespace</a><br />