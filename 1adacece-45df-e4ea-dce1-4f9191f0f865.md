# DoubleExtension.ThrowIfOutOfRange Method (Double, Double, Double, String, String)
 

Throws if *value* is less than *minimum* or greater than *maximum*.

**Namespace:**&nbsp;<a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Exceptions (in Plexdata.Utilities.Exceptions.dll) Version: 1.0.1+df9d13ef6f9b7216ba6ccad2ee128ae397ac8625

## Syntax

**C#**<br />
``` C#
public static void ThrowIfOutOfRange(
	this double value,
	double minimum,
	double maximum,
	string parameter,
	string message
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: System.Double<br />The value to be checked.</dd><dt>minimum</dt><dd>Type: System.Double<br />The lower limit to be checked.</dd><dt>maximum</dt><dd>Type: System.Double<br />The upper limit to be checked.</dd><dt>parameter</dt><dd>Type: System.String<br />The parameter name that caused the exception.</dd><dt>message</dt><dd>Type: System.String<br />A message describing the error.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type Double. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentOutOfRangeException</td><td>This exception is throw if *value* is less than *minimum* or greater than *maximum*.</td></tr></table>

## Remarks

This method throws an ArgumentOutOfRangeException(String, String) if value of *value* is less than value of *minimum* or greater than value of *maximum*. The value of *parameter* is used as parameter name and the value of *message* is used as message.

Attention, there is no check whether *minimum* is really less than or equal to *maximum*! It is the caller’s responsibility to ensure this.


## See Also


#### Reference
<a href="7ecf3708-6b5d-7479-cb5c-a1ca07b4e3b3">DoubleExtension Class</a><br /><a href="cc24c466-b440-b180-0546-f5bfedb05437">ThrowIfOutOfRange Overload</a><br /><a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions Namespace</a><br /><a href="326eaa24-cba5-2820-2396-5ac589fea4a0">DoubleExtension.ThrowIfOutOfRange(Double, Double, Double)</a><br /><a href="6908182f-8e7f-9cf9-c6fa-fbeb4f6398b0">DoubleExtension.ThrowIfOutOfRange(Double, Double, Double, String)</a><br /><a href="cf6b9eb1-8dae-6a3f-c28f-a0ab0f758038">DoubleExtension.ThrowIfOutOfRange(TException)(Double, Double, Double)</a><br /><a href="da9829d3-b4de-f24b-f49b-fd190e20a82a">DoubleExtension.ThrowIfOutOfRange(TException)(Double, Double, Double, String)</a><br /><a href="5fd199f3-fcd4-6029-eff4-2fc8b8554302">DoubleExtension.ThrowIfOutOfRange(TException)(Double, Double, Double, String, String)</a><br />