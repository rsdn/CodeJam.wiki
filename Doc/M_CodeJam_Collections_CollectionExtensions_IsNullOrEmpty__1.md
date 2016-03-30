# CollectionExtensions.IsNullOrEmpty(*T*) Method (ICollection(*T*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Indicates whether the specified collection is `null` or empty.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
[ContractAnnotationAttribute("collection:null => true")]
public static bool IsNullOrEmpty<T>(
	this ICollection<T> collection
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<PureAttribute>
<ContractAnnotationAttribute("collection:null => true")>
Public Shared Function IsNullOrEmpty(Of T) ( 
	collection As ICollection(Of T)
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<PureAttribute>]
[<ContractAnnotationAttribute("collection:null => true")>]
static member IsNullOrEmpty : 
        collection : ICollection<'T> -> bool 

```


#### Parameters
&nbsp;<dl><dt>collection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">System.Collections.Generic.ICollection</a>(*T*)<br />The collection to test for emptiness.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the *collection* parameter is `null` or empty; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="Overload_CodeJam_Collections_CollectionExtensions_IsNullOrEmpty">IsNullOrEmpty Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />