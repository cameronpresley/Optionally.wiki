# Result
This class should be used when modeling a type that can be one of two values. Either a `Success` or a `Failure`. This is typically used when you want to capture the reason why a value couldn't be calculated. If you don't need to know about the failure, consider using an [Option](https://github.com/cameronpresley/Optionally/wiki/Option/) instead.

## Success
**Signature:** `TSuccess -> Result<TSuccess, TFailure>`

Creates a Result<TSuccess, TFailure> with a Success value inside.

    Result<int, Exception>.Success(5);
    Result<string, List<Exception>>.Success("foo_bar_baz");

## Failure
**Signature:** `TFailure -> Result<TSuccess, TFailure>`

Creates a Result<TSuccess, TFailure> with a Failure value inside.

    Result<int, Exception>.Failure(new Exception("Couldn't find the value"));
    Result<int, string>.Failure("Nope, no luck here either....");

## Map 
**Signature:** `Func<TSuccess, V> -> Result<V, TFailure>`

Converts the `Result<TSuccess, TFailure>` to a `Result<V, TFailure>` by calling the mapper function on the Success value inside Result. If Result is a Failure, then Failure is returned.

    Result<int, string>.Failure("Whoops").Map(x => x + 5); // Result<int, string>.Failure("Whoops");
    Result<int, string>
        .Success(5)
        .Map(x => x*2.0)  // If the Result is a Success, then it's value is multiplied by 2.0
        // Result<double, string>.Success(10.0)

## AndThen
**Signature:** `Func<TSuccess, Result<V, TFailure> -> Result<V, TFailure>`

If Result is a Success, then the value is passed to the _binder_ function. If the Result is a Failure, then _binder_ is never called and Failure is returned

    private Result<int, Exception> PossibleDivide(int a, int b)
    {
        if (b == 0) return Result<int, Exception>.Failure(new ArgumentException("b cannot be 0."));
        return Option<int, Exception>.Success(a/b);
    }
    private Result<double, Exception> PossibleSquareRoot(int a)
    {
        if (a < 0) return Result<double,Exception>.Failure(new ArgumentException("a cannot be negative"));
        return Result<double, Exception>.Success(Math.Sqrt((double)a));
    }
    PossibleDivide(18, 2)    // returns Result<int, Exception>.Success(9);
        .AndThen(x => PossibleSquareRoot(x)) // returns Result<double, Exception>.Some(3)

    PossibleDivide(5, 0)     // returns Option<int, Exception>.Failure(ArgumentException("b cannot be 0."))
        .AndThen(x => PossibleSquareRoot(x)); // is never called because Result is a Failure

    PossibleDivide(10, -5)   // returns Result<int, Exception>.Success(-2)
        .AndThen(x => PossibleSquareRoot(x)); // is called, but returns Option<double, Exception>.Failure(ArgumentException("a cannot be negative")) since the value before was negative          

## Do
**Signature:** `Action<TSuccess>, Action<TFailure>`

Used at the end of the Result workflow, this method allows you to handle the current state of Result. If the Result is a Success, then `Action<TSuccess>` is called. However, if the Result is a Failure, then `Action<TFailure>` is called.

    private Result<int, Exception> PossibleDivide(int a, int b)
    {
        if (b == 0) return Result<int,Exception>.Failure(new ArgumentException("b cannot be 0"))
        return Result<int,Exception>.Success(a/b);
    }
    PossibleDivide(4,0)
      .Do(result => Console.WriteLine("The result is " + result),
           ex => Console.WriteLine("Couldn't calculate the result due to error: " + ex.Message));  // Output: "Couldn't calculate the result due to error: b cannot be 0"

    PossibleDivide(4, 2)
        .Do(result => Console.WriteLine("The result is " + result),
            ex => Console.WriteLine("Couldn't calculate the result due to error: " + ex.Message)); // Output: "The result is 2"

## Apply
**Signature:** `Func<T1, T2, TSuccess> -> Result<T1, TFailure> -> Result<T2, TFailure> -> Result<TSuccess, IEnumerable<TFailure>>`
**Signature:** `Func<T1, T2, T3, TSuccess> -> Result<T1, TFailure> -> Result<T2, TFailure> -> Result<T3, TFailure> -> Result<TSuccess, IEnumerable<TFailure>>

This function allows you to call a function using Result parameters. If all the parameters are Success, then a Success with the function result will be returned. If one or more of the Results are Failures, then a Failure Result with all the errors combined will be returned.

     Func<int, int, int> add = (a, b) => a + b;
     // If both arguments are Success
     var first = Result<int, Exception>.Success(5);
     var second = Result<int, Exception>.Success(10);
     var result = Result.Apply(add, first, second); // Result<int, IEnumerable<Exception>>.Success(15);

     // If both arguments are Failures
     Func<string, Result<int, Exception>> parseText = delegate(string s)
     {
          if (Int32.TryParse(s, out int value))
               return Result<int, Exception>.Success(value);
          else
               return Result<int, Exception>.Failure("Couldn't parse " + s + " as a number.");
     }
     var first = parseText("kumquats");
     var second = parseText("platypus");
     var result = Result.Apply(add, first, second); 
     /* Result<int, IEnumerable<Exception>>
            .Failure(new List<Exception>
                  {
                       new Exception("Couldn't parse kumquats as a number"), 
                       new Exception("Couldn't parse platypus as a number.")
                  }); */
