# NullableHelper.GetValueOrDefault(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Retrieves the value of the current <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable(T)</a> object, or value returned by factory.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static T GetValueOrDefault<T>(
	Nullable<T> value,
	Func<T> defaultFactory
)
where T : struct, new()

```

**VB**<br />
``` VB
Public Shared Function GetValueOrDefault(Of T As {Structure, New}) ( 
	value As Nullable(Of T),
	defaultFactory As Func(Of T)
) As T
```

**F#**<br />
``` F#
static member GetValueOrDefault : 
        value : Nullable<'T> * 
        defaultFactory : Func<'T> -> 'T  when 'T : struct, new()

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(*T*)<br />Nullable value.</dd><dt>defaultFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(*T*)<br />A function to return default value if the <a href="http://msdn2.microsoft.com/en-us/library/sksw8094" target="_blank">HasValue</a> property is `false`.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The underlying value type of the <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable(T)</a> generic type.</dd></dl>

#### Return Value
Type: *T*<br />The value of the <a href="http://msdn2.microsoft.com/en-us/library/ydkbatt6" target="_blank">Value</a> property if the <a href="http://msdn2.microsoft.com/en-us/library/sksw8094" target="_blank">HasValue</a> property is `true`; otherwise, the value returned by *defaultFactory* parameter.

## See Also


#### Reference
<a href="T_CodeJam_NullableHelper">NullableHelper Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />