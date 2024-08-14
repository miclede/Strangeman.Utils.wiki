# IValidationStrategy Interface Documentation
This will be expanded upon in the future, but is the core of my validation strategies that I use for confirming that a source is following a set of rules, the source's values are compared to the rules and a boolean is returned with the result.

## Class Definition
```csharp
namespace Strangeman.Utils.Strategy
{
    public interface IValidationStrategy<S, R>
    { ... }
}
```

## Fields

### `bool Validate(S source, R rules)`
Validates the source object against the provided rules.

- **Parameters:**
  - `source` (S): The source object to validate.
  - `rules` (R): The rules to apply for validation.
- **Returns:** `bool` - Returns `true` if the source object meets the validation rules; otherwise, `false`.

## Example Usage

To use the `IValidationStrategy` interface, you would implement it in a class where you define the specific validation logic. This implementation would take a source object and a set of rules, and determine whether the source object satisfies those rules.

## Additional Information

- **Generics:** The interface uses generics to allow flexibility in defining the types for the source object and the rules. This makes it adaptable to different validation scenarios.
- **Validation Logic:** The specific validation logic is defined in the implementation of the `Validate` method. This allows for custom validation strategies tailored to different needs.

## See Also

- [Validation Patterns](https://en.wikipedia.org/wiki/Validation_pattern) - Overview of validation patterns and strategies in software design.
- [IValidator Interface](https://docs.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.ivalidator) - A related interface for validation in .NET.
- [Generics in C#](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/) - Documentation on generics in C# and their usage.

