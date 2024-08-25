# ThrowIfNotEqualToExtension.ThrowIfNotEqualTo(*TValue*) Method (*TValue*, *TValue*, String, String)
 

Checks if *value* is not equal to *other*.

**Namespace:**&nbsp;<a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Exceptions (in Plexdata.Utilities.Exceptions.dll) Version: 1.0.2+f6f510c5e3b98d1ebaf5a18f1b89b56e0a091dd9

## Syntax

**C#**<br />
``` C#
public static TValue ThrowIfNotEqualTo<TValue>(
	this TValue value,
	TValue other,
	string parameter = null,
	string message = null
)
where TValue : Object, IEquatable<TValue>

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *TValue*<br />The value to be checked.</dd><dt>other</dt><dd>Type: *TValue*<br />The value to check against.</dd><dt>parameter (Optional)</dt><dd>Type: System.String<br />The name of affected call parameter.</dd><dt>message (Optional)</dt><dd>Type: System.String<br />The exception message to be used.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TValue</dt><dd>Type of an object derived from `IEquatable<T>`.</dd></dl>

#### Return Value
Type: *TValue*<br />Returns the *value* if no exception was thrown.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Remarks
This method checks if *value* is not equal to *other* and throws an `ArgumentOutOfRangeException` if so.

## Examples

The default exception of type `ArgumentOutOfRangeException` is thrown if the price is zero.

```
public void Process(Decimal price)
{
    price.ThrowIfNotEqualTo(Decimal.Zero, nameof(price), "Price must be zero.");
}
```


## See Also


#### Reference
<a href="dbc181dd-32ed-331f-b912-d0eddc25b325">ThrowIfNotEqualToExtension Class</a><br /><a href="6bc4da4c-70d8-3b3d-082d-0d1afe3b1411">ThrowIfNotEqualTo Overload</a><br /><a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions Namespace</a><br />