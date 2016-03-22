# InterlockedOperations.Initialize(*T*) Method (*T*, *T*, *T*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Initialize the value referenced by *target* in a thread-safe manner. The value is changed to *initializedValue* only if the current value is *uninitializedValue*.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static T Initialize<T>(
	ref T target,
	T initializedValue,
	T uninitializedValue
)
where T : class

```

**VB**<br />
``` VB
Public Shared Function Initialize(Of T As Class) ( 
	ByRef target As T,
	initializedValue As T,
	uninitializedValue As T
) As T
```

**F#**<br />
``` F#
static member Initialize : 
        target : 'T byref * 
        initializedValue : 'T * 
        uninitializedValue : 'T -> 'T  when 'T : not struct

```


#### Parameters
&nbsp;<dl><dt>target</dt><dd>Type: *T*<br />Reference to the target location.</dd><dt>initializedValue</dt><dd>Type: *T*<br />The value to use if the target is currently uninitialized.</dd><dt>uninitializedValue</dt><dd>Type: *T*<br />The uninitialized value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of value.</dd></dl>

#### Return Value
Type: *T*<br />The new value referenced by *target*. Note that this is nearly always more useful than the usual return from <a href="http://msdn2.microsoft.com/en-us/library/bb297966" target="_blank">CompareExchange(T)(T, T, T)</a> because it saves another read to *target*.

## See Also


#### Reference
<a href="T_CodeJam_Threading_InterlockedOperations">InterlockedOperations Class</a><br /><a href="Overload_CodeJam_Threading_InterlockedOperations_Initialize">Initialize Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />