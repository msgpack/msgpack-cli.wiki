As of 0.4, MessagePack for CLI supports 'Default Abstract Collections'. It means that if you use well known abstract collections, MessagePack for CLI built-in (and auto generated) serializers recognize them, handle them correctly. This means you can write following class declaration now:
```c#
public class Foo
{
    // Although IList<T> is abstract type (interface), you can specify it.
    public IList<int> Integers { get; set; }
}
```

## How to Handle Default Abstract Collections

Serializer library, namely `SerializationContext` recognizes default abstract collection types and their default implementations, so it simply returns serializers for default implementation classes instead of throwing exception.

## What are Default Abstract Collections

'Default collections' refers well known abstract collection types in BCL. Namely, following abstract types are considered as default collection:

<table>
<thead>
<tr><th>Abstract Default Collection Type</th><th>Default Implementation Type</th><th>Note</th></tr>
</thead>
<tfoot/>
<tbody>
<tr><td>`System.Collections.Generic.IEnumerable&lt;T&gt;`</td><td>`System.Collections.Generic.List&lt;T&gt;`</td><td>&nbsp;</td></tr>
<tr><td>`System.Collections.Generic.ICollection&lt;T&gt;`</td><td>`System.Collections.Generic.List&lt;T&gt;`</td><td>&nbsp;</td></tr>
<tr><td>`System.Collections.Generic.IList&lt;T&gt;`</td><td>`System.Collections.Generic.List&lt;T&gt;`</td><td>&nbsp;</td></tr>
<tr><td>`System.Collections.Generic.IDictionary&lt;TKey,TValue&gt;`</td><td>`System.Collections.Dictionary&lt;TKey,TValue&gt;`</td></tr>
<tr><td>`System.Collections.IEnumerable`</td><td>System.Collections.Generic.List&lt;MsgPack.MessagePackObject&gt;`</td><td>&nbsp;</td></tr>
<tr><td>`System.Collections.ICollection`</td><td>`System.Collections.List&lt;MsgPack.MessagePackObject&gt;`</td><td>&nbsp;</td></tr>
<tr><td>`System.Collections.IList`</td><td>`System.Collections.List&lt;MsgPack.MessagePackObject&gt;`</td><td>&nbsp;</td></tr>
<tr><td>`System.Collections.IDictionary`</td><td>`MsgPack.MessagePackObjectDictionary`</td><td>&nbsp;</td></tr>
<tr><td>`System.Collections.Generic.ISet&lt;T&gt;`</td><td>`System.Collections.Generic.HashSet&lt;T&gt;`</td><td>.NET 4.0 and greater.</td></tr>
<tr><td>`System.Collections.Generic.IReadOnlyCollection&lt;T&gt;`</td><td>`System.Collections.Generic.List&lt;T&gt;`</td><td>.NET 4.5 and greater</td></tr>
<tr><td>`System.Collections.Generic.IReadOnlyList&lt;T&gt;`</td><td>`System.Collections.Generic.List&lt;T&gt;`</td><td>.NET 4.5 and greater</td></tr>
<tr><td>`System.Collections.Generic.IReadOnlyDictionary&lt;TKey,TValue&gt;`</td><td>`System.Collections.Generic.Dictionary&lt;TKey,TValue&gt;`</td><td>.NET 4.5 and greater</td></tr>
</tbody>
</table>

## Overriding Default Implementation Classes

You can override default implementation classes by overriding default collcetion types as following:
```c#
var context = new SerializationContext();
// You can override all closed generic types by specifying generic type definition.
context.DefaultCollectionTypes.Register( typeof( IList<> ), typeof( Collection<> ) );

// You also able to override specific closed generic type by specifying closed generic type.
// For following example, other closed types including IList<string> etc. are not affected.
context.DefaultCollectionTypes.Register( typeof( IList<int> ), typeof( Collection<int> ) );
```