# Result
This class should be used when modeling a type that can be one of two values. Either a `Success` or a `Failure`. This is typically used when you want to capture the reason why a value couldn't be calculated. If you don't need to know about the failure, consider using an [Option](https://github.com/cameronpresley/Optionally/wiki/Option/) instead.

## Success
**Signature:** `TSuccess -> Result<TFailure, TSuccess>`

Creates a Result<TFailure, TSuccess> with a Success value inside.

    Result<Exception, int>.Success(5);
    Result<List<Exception>, string>.Success("foo_bar_baz");

## Failure
**Signature:** `TFailure -> Result<TFailure, TSuccess>`

Creates a Result<TFailure, TSuccess> with a Failure value inside.

    Result<Exception, int>.Failure(new Exception("Couldn't find the value"));
    Result<string, int>.Failure("Nope, no luck here either....");

## Map 
**Signature:** `Func<TSuccess, V> -> Result<TFailure, V>`

Converts the `Result<TFailure, TSuccess>` to a `Result<TFailure, V>` by calling the mapper function on the Success value inside Result. If Result is a Failure, then Failure is returned.

    Result<string, int>.Failure("Whoops").Map(x => x + 5); // Result<string, int>.Failure("Whoops");
    Result<string, int>
        .Success(5)
        .Map(x => x*2.0)  // If the Result is a Success, then it's value is multiplied by 2.0
        // Result<string, double>.Success(10.0)

## AndThen
**Signature:** `Func<TSuccess, Result<TFailure, V> -> Result<TFailure, V>`

If Result is a Success, then the value is passed to the _binder_ function. If the Result is a Failure, then _binder_ is never called and Failure is returned

    private Result<Exception, int> PossibleDivide(int a, int b)
    {
        if (b == 0) return Result<Exception, int>.Failure(new ArgumentException("b cannot be 0."));
        return Option<Exception, int>.Success(a/b);
    }
    private Result<Exception, double> PossibleSquareRoot(int a)
    {
        if (a < 0) return Result<Exception, double>.Failure(new ArgumentException("a cannot be negative"));
        return Result<Exception, double>.Success(Math.Sqrt((double)a));
    }
    PossibleDivide(18, 2)    // returns Result<Exception, int>.Success(9);
        .AndThen(x => PossibleSquareRoot(x)) // returns Result<Exception, double>.Some(3.0)

    PossibleDivide(5, 0)     // returns Option<Exception, int>.Failure(ArgumentException("b cannot be 0."))
        .AndThen(x => PossibleSquareRoot(x)); // is never called because Result is a Failure

    PossibleDivide(10, -5)   // returns Result<Exception, int>.Success(-2)
        .AndThen(x => PossibleSquareRoot(x)); // is called, but returns Option<Exception, double>.Failure(ArgumentException("a cannot be negative")) since the value before was negative          

## Do
**Signature:** `Action<TSuccess>, Action<TFailure>`

Used at the end of the Result workflow, this method allows you to handle the current state of Result. If the Result is a Success, then `Action<TSuccess>` is called. However, if the Result is a Failure, then `Action<TFailure>` is called.

    private Result<Exception, int> PossibleDivide(int a, int b)
    {
        if (b == 0) return Result<Exception, int>.Failure(new ArgumentException("b cannot be 0"))
        return Result<Exception, int>.Success(a/b);
    }
    PossibleDivide(4,0)
      .Do(result => Console.WriteLine("The result is " + result),
           ex => Console.WriteLine("Couldn't calculate the result due to error: " + ex.Message));  // Output: "Couldn't calculate the result due to error: b cannot be 0"

    PossibleDivide(4, 2)
        .Do(result => Console.WriteLine("The result is " + result),
            ex => Console.WriteLine("Couldn't calculate the result due to error: " + ex.Message)); // Output: "The result is 2"

## Apply
**Signature:** `Func<T1, T2, TSuccess> -> Result<TFailure, T1> -> Result<TFailure, T2> -> Result<IEnumerable<TFailure>, TSuccess>`
**Signature:** `Func<T1, T2, T3, TSuccess> -> Result<TFailure, T1> -> Result<TFailure, T2> -> Result<TFailure, T3> -> Result<IEnumerable<TFailure>, TSuccess>

This function allows you to call a function using Result parameters. If all the parameters are Success, then a Success with the function result will be returned. If one or more of the Results are Failures, then a Failure Result with all the errors combined will be returned.

     Func<int, int, int> add = (a, b) => a + b;
     // If both arguments are Success
     var first = Result<Exception, int>.Success(5);
     var second = Result<Exception, int>.Success(10);
     var result = Result.Apply(add, first, second); // Result<IEnumerable<Exception>, int>.Success(15);

     // If both arguments are Failures
     Func<string, Result<Exception, int>> parseText = delegate(string s)
     {
          if (Int32.TryParse(s, out int value))
               return Result<Exception, int>.Success(value);
          else
               return Result<Exception, int>.Failure("Couldn't parse " + s + " as a number.");
     }
     var first = parseText("kumquats");
     var second = parseText("platypus");
     var result = Result.Apply(add, first, second); 
     /* Result<IEnumerable<Exception>, int>
            .Failure(new List<Exception>
                  {
                       new Exception("Couldn't parse kumquats as a number"), 
                       new Exception("Couldn't parse platypus as a number.")
                  }); */
