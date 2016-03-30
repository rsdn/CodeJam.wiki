# ParallelExtensions Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Parallel extensions.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Threading.ParallelExtensions<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public static class ParallelExtensions
```

**VB**<br />
``` VB
<ExtensionAttribute>
<PublicAPIAttribute>
Public NotInheritable Class ParallelExtensions
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
[<PublicAPIAttribute>]
type ParallelExtensions =  class end
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel_1">RunInParallel(IEnumerable(Action), String)</a></td><td>
Runs in parallel provided source of actions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel">RunInParallel(IEnumerable(Action), Int32, String)</a></td><td>
Runs in parallel provided source of actions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel__1">RunInParallel(T)(IEnumerable(T), Action(T), String)</a></td><td>
Runs in parallel actions for provided data source.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel__1_1">RunInParallel(T)(IEnumerable(T), Int32, Action(T), String)</a></td><td>
Runs in parallel actions for provided data source.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel__2">RunInParallel(TSource, TTarget)(IEnumerable(TSource), Func(TSource, TTarget), Action(TTarget), String)</a></td><td>
Implements Provider-Consumer pattern.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel__2_1">RunInParallel(TSource, TTarget)(IEnumerable(TSource), Func(TSource, TTarget), Int32, Action(TTarget), String)</a></td><td>
Implements Provider-Consumer pattern.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel__2_2">RunInParallel(TSource, TTarget)(IEnumerable(TSource), Int32, Func(TSource, TTarget), Action(TTarget), String)</a></td><td>
Implements Provider-Consumer pattern.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel__2_3">RunInParallel(TSource, TTarget)(IEnumerable(TSource), Int32, Func(TSource, TTarget), Int32, Action(TTarget), String)</a></td><td>
Implements Provider-Consumer pattern.</td></tr></table>&nbsp;
<a href="#parallelextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />