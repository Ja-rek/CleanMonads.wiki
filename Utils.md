# Utils

## Parsers
Optionaly you can use utils to parse string.

For example:
```csharp
BoolParser.Parse("True"); // returns Maybe<bool>
BoolParser.Parse("True", AppStatus.Erro); // returns Either<AppStatus, bool>
//etc...
```