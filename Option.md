# Option
This class should be used when modeling a type that can either have a value or not. Anytime you find yourself returning a null when a value can't be returned, think about using an Option. However, if you need to know the reason why the value could not be returned, think about using a [Result](https://github.com/cameronpresley/Optionally/wiki/Result) instead.

## Some
**Signature:** `T -> Option<T>`

Creates an Option<T> with the value inside. This typically represents the value that was found.

    Option.Some(5);
    Option.Some(new List<string>{"one", "two", "three"});

## No
**Signature:** `Option<T>`

Creates an Option<T> with no value specified. This typically represents not finding a value

    Option.No<int>();
    Option.No<List<string>>();

## Map 
**Signature:** `Func<T, U> -> Option<U>`

Converts the `Option<T>` to an `Option<U>` by calling the mapper function on the value inside the Option. If the Option does not have a value, then None is returned.

    Option.No<int>().Map(x => x * 2); // Option.No<int>();
    Option
        .Some(new List<int>{22, 42})                  // Create an Option with a list of two integers
        .Map(list => list.Select(i => i.ToString()))  // If the Option has a value, convert the list of ints to a list of strings
        // Option.Some(new List<string>{"22","42")

## AndThen
**Signature:** `Func<T, Option<U> -> Option<U>`

If the Option has a value, then the value is passed to the _binder_ function. If the Option doesn't have a value, then the _binder_ is never called and None is returned. This is useful for when you want to short-circuit and not run any functions if Option is None.

    private IOption<int> PossibleDivide(int a, int b)
    {
        if (b == 0) return Option.No<int>();
        return Option.Some(a/b);
    }
    private IOption<double> PossibleSquareRoot(int a)
    {
        if (a < 0) return Option.No<int>();
        return Option.Some(Math.Sqrt((double)a));
    }
    PossibleDivide(18, 2)    // returns Option.Some(9);
        .AndThen(x => PossibleSquareRoot(x)) // returns Option.Some(3)

    PossibleDivide(5, 0)     // returns Option.No<int>()
        .AndThen(x => PossibleSquareRoot(x)); // is never called because Option is None

    PossibleDivide(10, -5)   // returns Option.Some(-2)
        .AndThen(x => PossibleSquareRoot(x)); // is called, but returns Option.No<double> since the value before was negative          

## Do
**Signature:** `Action, Action<T>`

Used at the end of the Option workflow, this method allows you to handle the kind of Option. If the Option has a value, then `Action<T>` is called. However, if there is no value, then `Action` is called.

    private IOption<int> PossibleDivide(int a, int b)
    {
        if (b == 0) return Option.No<int>();
        return Option.Some(a/b);
    }
    PossibleDivide(4,0)
      .Do(x => Console.WriteLine("The result is " + x),
          () => Console.WriteLine("Couldn't calculate the result"));  // Output: "Couldn't calculate the result"
    PossibleDivide(4, 2)
        .Do(x => Console.WriteLine("The result is " + x),
            () => Console.WriteLine("Couldn't calculate the result")); // Output: "The result is 2"

## Where
**Signature:** `Func<T, bool> -> Option<T>`

This method allows you to verify if the Option fulfills the criteria. If the Option is Some and the filter returns true on the value, then Some is returned. Otherwise, None is returned. A typical use of this function is to chain multiple validation functions on a single value.

    Func<int, bool> isEven = num => num % 2 == 0;
    Func<int, bool> isPositive = num => num > 0;

    Option.Some(2).Where(isEven).Where(isPositive); // Option<int>.Some(2);
    Option.Some(5).Where(isEven).Where(isPositive); // Option<int>.None(); Also, the isPositive function was never called
    Option.Some(-6).Where(isEven).Where(isPositive); // Option<int>.None();

## Match
**Signature:** `ifNone:Func<U> -> ifSome:Func<T, U> -> U`

This method allows you to leave the Option context and work on the value specifically. If the Option is None, then Match will call the `ifNone` function, otherwise the `ifSome` function will be called. This function is typically used near the boundary of your application.

    Func<int, bool> isEven = num => num % 2 == 0;
    Option.Some(2).Match(() => 0, x => x); // 2
    Option.No<int>().Match(() => 0, x => x); // 0

## Apply
**Signature:** `Func<T1, T2, TResult>, Option<T1>, Option<T2> -> Option<TResult>`

**Signature:** `Func<T1, T2, T3, TResult>, Option<T1>, Option<T2>, Option<T3> -> Option<TResult>`

This method allows you to call a function with Option arguments. If all the arguments are Some, then Some is returned. Otherwise, None is returned. This is typically used for validating data, but the validations can happen in parallel.

    // Attempts to convert a string to an integer
    Func<string, IOption<int>> parseString = delegate(string s){
        int value;
        if (!Int32.TryParse(s, out value))
            return Option.No<int>();
        return Option.Some(value);
    };
    // Adds two numbers together
    Func<int, int, int> add = (a, b) => a + b;

    // Attempt to parse string to numbers. If it does, then  
    var firstArg = parseString("4");
    var secondArg = parseString("6");
    Option.Apply(add, firstArg, secondArg); // Option.Some(10);

    var firstArg = parseString("platypus");
    var secondArg = parseString("12");
    Option.Apply(add, firstArg, secondArg); // Option.No<int>();

## Wrap
**Signature:** `Func<T> -> Option<T>`

This method allows you to wrap the call of a function into an Option. This is useful when working with functions that may return a value or would throw an exception and you can't modify the function. If calling the function succeeds, then `Some<T>` is returned. Otherwise, `No<T>` is returned

     int getNumber() => 2;
     Option.Wrap(getNumber); // Option.Some(2);

     Record getRecord() => throw new Exception("Can't find the record");
     Option.Wrap(getRecord); // Option.No<Record>();
