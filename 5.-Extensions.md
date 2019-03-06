# Extensions

## Linq

```csharp
items.ElementAtOrNoghing(5);
items.FirstOrLeft("Error");
// etc...

// Special methods
items.Values(); // returns existing values.
items.AggregateLefts(); // returns all lefts as string.
items.Rights();
items.Lefts();
```

## Parsers

```csharp
var val = "25";

val.ParseToInt(); // returns Maybe<int>
val.ParseToInt(left: "Error"); // returns Either<string, int>
// etc...
```