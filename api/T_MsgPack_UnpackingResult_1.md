# UnpackingResult(*T*) Structure
 

Represents result of direct conversion from the byte array.

**Namespace:**&nbsp;<a href="N_MsgPack">MsgPack</a><br />**Assembly:**&nbsp;MsgPack (in MsgPack.dll) Version: 0.6.0

## Syntax

**C#**<br />
``` C#
public struct UnpackingResult<T> : IEquatable<UnpackingResult<T>>

```

**VB**<br />
``` VB
Public Structure UnpackingResult(Of T)
	Implements IEquatable(Of UnpackingResult(Of T))
```

**VB Usage**<br />
``` VB Usage
Dim instance As UnpackingResult(Of T)
```

**C++**<br />
``` C++
generic<typename T>
public value class UnpackingResult : IEquatable<UnpackingResult<T>>
```

**F#**<br />
``` F#
[<SealedAttribute>]
type UnpackingResult<'T> =  
    struct
        interface IEquatable<UnpackingResult<'T>>
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of value.</dd></dl>&nbsp;
The UnpackingResult(T) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_UnpackingResult_1_ReadCount">ReadCount</a></td><td>
Get read bytes count from input byte array.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MsgPack_UnpackingResult_1_Value">Value</a></td><td>
Get retrieved value from the byte array.</td></tr></table>&nbsp;
<a href="#unpackingresult(*t*)-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_UnpackingResult_1_Equals_1">Equals(Object)</a></td><td>
Compare two instances are equal.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_self">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_UnpackingResult_1_Equals">Equals(UnpackingResult(T))</a></td><td>
Compare two instances are equal.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_UnpackingResult_1_GetHashCode">GetHashCode</a></td><td>
Get hash code of this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_self">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MsgPack_UnpackingResult_1_ToString">ToString</a></td><td>
Get string representation of this object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_self">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#unpackingresult(*t*)-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_UnpackingResult_1_op_Equality">Equality</a></td><td>
Compare two instances are equal.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MsgPack_UnpackingResult_1_op_Inequality">Inequality</a></td><td>
Compare two instances are not equal.</td></tr></table>&nbsp;
<a href="#unpackingresult(*t*)-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_MsgPack">MsgPack Namespace</a><br />