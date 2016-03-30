# DisposableExtensions Class
 _**\[This is preliminary documentation and is subject to change.\]**_

The <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> extensions.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.DisposableExtensions<br />
**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public static class DisposableExtensions
```

**VB**<br />
``` VB
<ExtensionAttribute>
<PublicAPIAttribute>
Public NotInheritable Class DisposableExtensions
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
[<PublicAPIAttribute>]
type DisposableExtensions =  class end
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_DisposableExtensions_DisposeAll">DisposeAll(IEnumerable(IDisposable))</a></td><td>
Invokes the dispose for each item in the *disposables*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_DisposableExtensions_DisposeAll_1">DisposeAll(IEnumerable(IDisposable), Func(Exception, Boolean))</a></td><td>
Invokes the dispose for each item in the *disposables*.</td></tr></table>&nbsp;
<a href="#disposableextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />