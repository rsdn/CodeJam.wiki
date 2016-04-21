# CodeJam Namespace
 _**\[This is preliminary documentation and is subject to change.\]**_


The CodeJam namespace contains classes that contains commonly-used functionality.

Classes also provide some useful algorithms, common assertion methods, helpers for <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, useful <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func(TResult)</a> instances.



## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Algorithms">Algorithms</a></td><td>
Miscellaneous algorithms</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Code">Code</a></td><td>
Assertions class. Part that excluded from debug assertions generation.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_CodeExceptions">CodeExceptions</a></td><td>
Exception factory class</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_DebugCode">DebugCode</a></td><td>
Debug-time assertions class. Common constants</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Disposable">Disposable</a></td><td>
Helper methods for <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_DisposableExtensions">DisposableExtensions</a></td><td>
The <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> extensions.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Fn">Fn</a></td><td>
Helper methods for <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func(TResult)</a> delegate.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Fn_1">Fn(T)</a></td><td>
Helper methods for <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func(TResult)</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_HashCode">HashCode</a></td><td>
Hash code helper methods.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Memory">Memory</a></td><td>
The utility class for working with arrays of primitive types.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_NamespaceDoc">NamespaceDoc</a></td><td /></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Option">Option</a></td><td>
Methods to work with <a href="T_CodeJam_Option_1">Option(T)</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_ValueTuple">ValueTuple</a></td><td>
Provides static methods for creating tuple structs.</td></tr></table>

## Structures
&nbsp;<table><tr><th></th><th>Structure</th><th>Description</th></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_Disposable_AnonymousDisposable">Disposable.AnonymousDisposable</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> implementation that calls supplied action on <a href="M_CodeJam_Disposable_AnonymousDisposable_Dispose">Dispose()</a>.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_Disposable_EmptyDisposable">Disposable.EmptyDisposable</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> implementation with no action on <a href="M_CodeJam_Disposable_EmptyDisposable_Dispose">Dispose()</a></td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_Option_1">Option(T)</a></td><td>
Represents a value type that can be assigned null.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_ValueTuple_2">ValueTuple(T1, T2)</a></td><td>
Represents a 2-tuple.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_ValueTuple_3">ValueTuple(T1, T2, T3)</a></td><td>
Represents a 3-tuple.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_ValueTuple_4">ValueTuple(T1, T2, T3, T4)</a></td><td>
Represents a 4-tuple.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_ValueTuple_5">ValueTuple(T1, T2, T3, T4, T5)</a></td><td>
Represents a 5-tuple.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_ValueTuple_6">ValueTuple(T1, T2, T3, T4, T5, T6)</a></td><td>
Represents a 6-tuple.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_ValueTuple_7">ValueTuple(T1, T2, T3, T4, T5, T6, T7)</a></td><td>
Represents a 7-tuple.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_ValueTuple_8">ValueTuple(T1, T2, T3, T4, T5, T6, T7, T8)</a></td><td>
Represents a 8-tuple.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_CodeJam_IValueTuple">IValueTuple</a></td><td>
Common interface for all tuples.</td></tr></table>&nbsp;
