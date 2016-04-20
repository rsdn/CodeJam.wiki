# InterlockedOperations Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Provides a helper class for initializing a values in a thread-safe manner.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Threading.InterlockedOperations<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static class InterlockedOperations
```

**VB**<br />
``` VB
Public NotInheritable Class InterlockedOperations
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type InterlockedOperations =  class end
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Initialize">Initialize(Double, Double)</a></td><td>
Initialize the value referenced by *target* in a thread-safe manner. The value is changed to *value* only if the current value is default(double).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Initialize_2">Initialize(Int32, Int32)</a></td><td>
Initialize the value referenced by *target* in a thread-safe manner. The value is changed to *value* only if the current value is default(int).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Initialize_4">Initialize(Int64, Int64)</a></td><td>
Initialize the value referenced by *target* in a thread-safe manner. The value is changed to *value* only if the current value is default(long).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Initialize_6">Initialize(Single, Single)</a></td><td>
Initialize the value referenced by *target* in a thread-safe manner. The value is changed to *value* only if the current value is default(float).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Initialize_1">Initialize(Double, Double, Double)</a></td><td>
Initialize the value referenced by *target* in a thread-safe manner. The value is changed to *initializedValue* only if the current value is *uninitializedValue*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Initialize_3">Initialize(Int32, Int32, Int32)</a></td><td>
Initialize the value referenced by *target* in a thread-safe manner. The value is changed to *initializedValue* only if the current value is *uninitializedValue*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Initialize_5">Initialize(Int64, Int64, Int64)</a></td><td>
Initialize the value referenced by *target* in a thread-safe manner. The value is changed to *initializedValue* only if the current value is *uninitializedValue*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Initialize_7">Initialize(Single, Single, Single)</a></td><td>
Initialize the value referenced by *target* in a thread-safe manner. The value is changed to *initializedValue* only if the current value is *uninitializedValue*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Initialize__1">Initialize(T)(T, T)</a></td><td>
Initialize the value referenced by *target* in a thread-safe manner. The value is changed to *value* only if the current value is default(T).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Initialize__1_1">Initialize(T)(T, T, T)</a></td><td>
Initialize the value referenced by *target* in a thread-safe manner. The value is changed to *initializedValue* only if the current value is *uninitializedValue*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Update_1">Update(Double, Func(Double, Double))</a></td><td>
Implements lock-free update pattern implementation based on compare-and-swap loop</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Update_2">Update(Int32, Func(Int32, Int32))</a></td><td>
Implements lock-free update pattern implementation based on compare-and-swap loop</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Update_4">Update(Int64, Func(Int64, Int64))</a></td><td>
Implements lock-free update pattern implementation based on compare-and-swap loop</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Update_6">Update(Single, Func(Single, Single))</a></td><td>
Implements lock-free update pattern implementation based on compare-and-swap loop</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Update">Update(Double, Double, Func(Double, Double, Double))</a></td><td>
Implements lock-free update pattern implementation based on compare-and-swap loop</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Update_3">Update(Int32, Int32, Func(Int32, Int32, Int32))</a></td><td>
Implements lock-free update pattern implementation based on compare-and-swap loop</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Update_5">Update(Int64, Int64, Func(Int64, Int64, Int64))</a></td><td>
Implements lock-free update pattern implementation based on compare-and-swap loop</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Update_7">Update(Single, Single, Func(Single, Single, Single))</a></td><td>
Implements lock-free update pattern implementation based on compare-and-swap loop</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Update__1">Update(T)(T, Func(T, T))</a></td><td>
Implements lock-free update pattern implementation based on compare-and-swap loop</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Update__1_1">Update(T)(T, T, Func(T, T, T))</a></td><td>
Implements lock-free update pattern implementation based on compare-and-swap loop</td></tr></table>&nbsp;
<a href="#interlockedoperations-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />