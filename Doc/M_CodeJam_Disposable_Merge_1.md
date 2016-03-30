# Disposable.Merge Method (IDisposable[])
 _**\[This is preliminary documentation and is subject to change.\]**_

Combine multiple <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> instances into single one.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static IDisposable Merge(
	params IDisposable[] disposables
)
```

**VB**<br />
``` VB
<NotNullAttribute>
<PureAttribute>
Public Shared Function Merge ( 
	ParamArray disposables As IDisposable()
) As IDisposable
```

**F#**<br />
``` F#
[<NotNullAttribute>]
[<PureAttribute>]
static member Merge : 
        disposables : IDisposable[] -> IDisposable 

```


#### Parameters
&nbsp;<dl><dt>disposables</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">System.IDisposable</a>[]<br />\[Missing <param name="disposables"/> documentation for "M:CodeJam.Disposable.Merge(System.IDisposable[])"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a><br />\[Missing <returns> documentation for "M:CodeJam.Disposable.Merge(System.IDisposable[])"\]

## See Also


#### Reference
<a href="T_CodeJam_Disposable">Disposable Class</a><br /><a href="Overload_CodeJam_Disposable_Merge">Merge Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />