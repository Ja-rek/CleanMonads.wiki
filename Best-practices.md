# Best practices                                                                                                                  
                 
## Do not assert null any more
                               
I Recommend to use Fody/NullGuard with Clean Monads.
                                                     
With [Fody/NullGuard](https://github.com/Fody/NullGuard) you don't need to create constraint of parameters by hand.
Like:                                                                                                              
      
```csharp
  ChangeName(string name)               
  {                                                            
     if(name == null) throw new Exception();            
```                                                                
 The "Fody/NullGuard" will be checking all parameters automatically.
                                                                    
 ## Do not retrieve a value for comparison
  
 If you like to compare a value of "Maybe" or "Either" you don't need to retrieve the value.
  
 Like that: ``id.Value == 5``
  
 You can do just like that: 
  
 ```csharp
 var id = Just(5);
 var wrongId = NothingOf<int>;
  
 Id == 5 
  //or 
 Id == wrongId
 ```
  
 ## Do not name methods in a special way
  
Using a name like "MaybeGetId" or "TryGetId" has no sense and can only confuse. You're using the special type to show that the method can return alternative value. Visual Studio or any editor even Vim can show the returns type in "IntelliSense".

Somebody who will read the code will also see the method to retrieve a value.

Like this one:

 ```csharp
 GetName().DoWhenRight(Console.WritLine);
 ```
## Return Nothing

You can be confused about why in "MabyFactory" "Nothing" is represented as Method and Property.

So let's take a look at it:
```csharp
return Nothing; // returns Maybe<NotDefined>
return NothingOf<int>(); // returns Maybe<int>
```

As you see property ``Nothing`` is returning `Maybe<NotDefined>`. This version you should use when there is a possibility to implicitly cast. 

For example:

```csharp
public Maybe<int> GetId()
{
    return Nothing; // You can treat it just like shortened version of `NothingOf<int>`.
}
```
For "reference type" like `Maybe<object>`, you can return simply a null.

```csharp
public Maybe<object> GetId()
{
    return null;
}
```


The `NothingOf` you should use when you want to create a "Maybe" of a specific type which has status Nothing. Status nothing means empty.

```csharp
var val = NothingOf<int>;
```