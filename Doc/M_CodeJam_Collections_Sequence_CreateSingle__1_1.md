# Sequence.CreateSingle(*T*) Method (*T*)
 

Creates a single element sequence.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<T> CreateSingle<T>(
	T element
)

```

**VB**<br />
``` VB
Public Shared Function CreateSingle(Of T) ( 
	element As T
) As IEnumerable(Of T)
```

**F#**<br />
``` F#
static member CreateSingle : 
        element : 'T -> IEnumerable<'T> 

```


#### Parameters
&nbsp;<dl><dt>element</dt><dd>Type: *T*<br />Element instance to create sequence from.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of element.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*)<br />Single element sequence

## See Also


#### Reference
<a href="T_CodeJam_Collections_Sequence">Sequence Class</a><br /><a href="Overload_CodeJam_Collections_Sequence_CreateSingle">CreateSingle Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />