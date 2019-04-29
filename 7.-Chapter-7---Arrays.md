### Basic Vocabulary
|Term |Definition |
|-----|-----------|
|Size Declarator |Only used when defining the size of the array for how many elements you need |
|Size of the Array |Total number of bytes allocated for the array |

### Key Facts
- When using an initialization list you don’t need to use a size declarator
  - An example where n is the __size declarator__ (total number of elements in the array)

    |Size Declarator |Referencing with an Index |
    |----------------|--------------------------|
    | `int arr[n];`   | `arr[n-1];`             |
