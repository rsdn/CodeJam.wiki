# Lazy.Create(*T*) Method (LazyThreadSafetyMode)
 _**\[This is preliminary documentation and is subject to change.\]**_

Initializes a new instance of the <a href="http://msdn2.microsoft.com/en-us/library/dd642331" target="_blank">Lazy(T)</a> class. When lazy initialization occurs, the default constructor of the target type is used.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Lazy<T> Create<T>(
	LazyThreadSafetyMode mode
)

```

**VB**<br />
``` VB
Public Shared Function Create(Of T) ( 
	mode As LazyThreadSafetyMode
) As Lazy(Of T)
```

**F#**<br />
``` F#
static member Create : 
        mode : LazyThreadSafetyMode -> Lazy<'T> 

```


#### Parameters
&nbsp;<dl><dt>mode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ee792576" target="_blank">System.Threading.LazyThreadSafetyMode</a><br />One of the enumeration values that specifies the thread safety mode.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of object that is being lazily initialized.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd642331" target="_blank">Lazy</a>(*T*)<br />New <a href="http://msdn2.microsoft.com/en-us/library/dd642331" target="_blank">Lazy(T)</a> instance.

## See Also


#### Reference
<a href="T_CodeJam_Lazy">Lazy Class</a><br /><a href="Overload_CodeJam_Lazy_Create">Create Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />