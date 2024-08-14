# BiDictionary<TKey, TValue>
The BiDictionary<TKey, TValue> class is a specialized dictionary that allows you to map keys to values and also values to keys, essentially allowing for two-way lookup. This means you can quickly find the corresponding value for a given key, or find the corresponding key for a given value. Both keys and values are unique, so each key maps to one value and vice versa.

## Class Definition
```csharp
namespace Strangeman.Utils
{
    public class BiDictionary<TKey, TValue> : IEnumerable<KeyValuePair<TKey, TValue>>
    { ... }
}
```

## Key Features

  * Bidirectional Lookup: You can search for a value using a key or search for a key using a value.
  * Unique Pairs: Each key and value must be unique, preventing duplicate entries.
  * Removal Operations: You can remove entries by either key or value.
  * Enumeration: You can iterate over the key-value pairs.

## Common Use Cases:

  * Mapping Identifiers: Useful in scenarios where you need to convert between two types of identifiers, such as between an ID and a name.
  * Reverse Lookup: Quickly find a key given a value, which is not possible with a standard dictionary.

## Usage

This class is useful when you need a bidirectional mapping between keys and values, such as in scenarios where both elements of a pair must be unique. The example below demonstrates how to use the `BiDictionary<TKey, TValue>`.
```csharp
var biDict = new BiDictionary<int, string>();

// Adding entries
biDict.TryAdd(1, "One");
biDict.TryAdd(2, "Two");

// Lookup by key
string value = biDict.GetValueByKey(1);  // Outputs: "One"

// Lookup by value
int key = biDict.GetKeyByValue("Two");  // Outputs: 2

// Removing an entry by key
biDict.RemoveByKey(1);

// Removing an entry by value
biDict.RemoveByValue("Two");
```

## Additional Information
  * Bidirectional Mapping: The BiDictionary class is designed for scenarios where you need to access both the key and value from either direction. This can be particularly useful in cases where you have a unique mapping and need to perform lookups efficiently.
  * Uniqueness: Both keys and values are enforced to be unique within the dictionary. If you attempt to add a key-value pair where either the key or the value already exists, an ArgumentException will be thrown.
  * Performance Considerations: Since the dictionary maintains two separate dictionaries for keys-to-values and values-to-keys, operations such as lookups, additions, and removals are efficient. However, keep in mind that the memory usage is doubled compared to a standard dictionary due to the maintenance of these dual mappings.

## See Also
  * [Dictionary<TKey, TValue> Class](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2) - Official documentation for the standard Dictionary<TKey, TValue> class in .NET.
  * [HashSet<T> Class](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.hashset-1) - Provides information on HashSet<T>, which may be useful for understanding hash-based collections.
  * [Two-Way Mapping in Data Structures](https://en.wikipedia.org/wiki/Bidirectional_map) - Overview of bidirectional or two-way maps and their use cases.