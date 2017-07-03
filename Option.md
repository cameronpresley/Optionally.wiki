# Option
This class should be used when modeling a type that can either have a value or not. Anytime you find yourself returning a null when a value can't be returned, think about using an Option. However, if you need to know the reason why the value could not be returned, think about using a [Result](https://github.com/cameronpresley/Optionally/wiki/Result) instead.

## Some
**Signature:** `T -> Option<T>`

Creates an Option<T> with the value inside. This typically represents the value that was found.

    Option<int>.Some(5);
    Option<List<string>>.Some(new List<string>{"one", "two", "three"});

## None
**Signature:** `Option<T>`

Creates an Option<T> with no value specified. This typically represents not finding a value

    Option<int>.None();
    Option<List<string>>.None();

## Map 
**Signature:** `Func<T, U> -> Option<U>`

Converts the `Option<T>` to an `Option<U>` by calling the mapper function on the value inside the Option. If the Option does not have a value, then None is returned.

    Option<int>.None().Map(x => x * 2); // Option<int>.None();
    Option<List<int>>
        .Some(new List<int>{22, 42})                  // Create an Option with a list of two integers
        .Map(list => list.Select(i => i.ToString()))  // If the Option has a value, convert the list of ints to a list of strings
        // Option<List<string>>.Some(new List<string>{"22","42")

## AndThen
**Signature:** `Func<T, Option<U> -> Option<U>`

If the Option has a value, then the value is passed to the _binder_ function. If the Option doesn't have a value, then the _binder_ is never called and None is returned. This is useful for when you want to short-circuit and not run any functions if Option is None.

    private Option<int> PossibleDivide(int a, int b)
    {
        if (b == 0) return Option<int>.None();
        return Option<int>.Some(a/b);
    }
    private Option<double> PossibleSquareRoot(int a)
    {
        if (a < 0) return Option<int>.None();
        return Option<double>.Some(Math.Sqrt((double)a));
    }
    PossibleDivide(18, 2)    // returns Option<int>.Some(9);
        .AndThen(x => PossibleSquareRoot(x)) // returns Option<double>.Some(3)

    PossibleDivide(5, 0)     // returns Option<int>.None()
        .AndThen(x => PossibleSquareRoot(x)); // is never called because Option is None

    PossibleDivide(10, -5)   // returns Option<int>.Some(-2)
        .AndThen(x => PossibleSquareRoot(x)); // is called, but returns Option<double>.None since the value before was negative          

## Do
**Signature:** `Action<T>, Action`

Used at the end of the Option workflow, this method allows you to handle the kind of Option. If the Option has a value, then `Action<T>` is called. However, if there is no value, then `Action` is called.

    private Option<int> PossibleDivide(int a, int b)
    {
        if (b == 0) return Option<int>.None();
        return Option<int>.Some(a/b);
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

    Option<int>.Some(2).Where(isEven).Where(isPositive); // Option<int>.Some(2);
    Option<int>.Some(5).Where(isEven).Where(isPositive); // Option<int>.None(); Also, the isPositive function was never called
    Option<int>.Some(-6).Where(isEven).Where(isPositive); // Option<int>.None();

## Apply
**Signature:** `Func<T1, T2, T3>, Option<T1>, Option<T2> -> Option<T3>`

**Signature:** `Func<T1, T2, T3, T4>, Option<T1>, Option<T2>, Option<T3> -> Option<T4>`

This method allows you to call a function with Option arguments. If all the arguments are Some, then Some is returned. Otherwise, None is returned. This is typically used for validating data, but the validations can happen in parallel.

    // Attempts to convert a string to an integer
    Func<string, Option<int>> parseString = delegate(string s){
        int value;
        if (!Int32.TryParse(s, out value))
            return Option<int>.None();
        return Option<int>.Some(value);
    };
    // Adds two numbers together
    Func<int, int, int> add = (a, b) => a + b;

    // Attempt to parse string to numbers. If it does, then  
    var firstArg = parseString("4");
    var secondArg = parseString("6");
    Option<int>.Apply(add, firstArg, secondArg); // Option<int>.Some(10);

    var firstArg = parseString("platypus");
    var secondArg = parseString("12");
    Option<int>.Apply(add, firstArg, secondArg); // Option<int>.None();

    
