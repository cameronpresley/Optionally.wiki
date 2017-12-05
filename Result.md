# Result
This class should be used when modeling a type that can be one of two values. Either a `Success` or a `Failure`. This is typically used when you want to capture the reason why a value couldn't be calculated. If you don't need to know about the failure, consider using an [Option](https://github.com/cameronpresley/Optionally/wiki/Option/) instead.

## Success
**Signature:** `TSuccess -> Result<TFailure, TSuccess>`

Creates a Result<TFailure, TSuccess> with a Success value inside.

    Result.Success<Exception, int>(5);
    Result.Success<List<Exception>, string>("foo_bar_baz");

## Failure
**Signature:** `TFailure -> Result<TFailure, TSuccess>`

Creates a Result<TFailure, TSuccess> with a Failure value inside.

    Result.Failure<Exception, int>(new Exception("Couldn't find the value"));
    Result.Failure<string, int>("Nope, no luck here either....");

## Map 
**Signature:** `Func<TSuccess, V> -> Result<TFailure, V>`

Converts the `Result<TFailure, TSuccess>` to a `Result<TFailure, V>` by calling the mapper function on the Success value inside Result. If Result is a Failure, then Failure is returned.

    Result.Failure<string, int>("Whoops").Map(x => x + 5); // Result.Failure<string, int>("Whoops");
    Result.Success<string, int>(5)
        .Map(x => x*2.0)  // If the Result is a Success, then it's value is multiplied by 2.0
        // Result.Success<string, double>(10.0)

## BiMap
**Signature:** `Func<TFailure, UFailure>, Func<TSuccess, USuccess> -> Result<UFailure,USuccess>`

When working with Results, it's common to need to go from one error type to another (for example, going from Exception to String). If Result is a Success, then it's converted to a Result<UFailure,USuccess> by using the success mapping function. Otherwise, the Result is converted to a Result<UFailure, USuccess> by using the failure mapping function.

     public struct Record
     {
       public Id {get; set;}
     }
     Func<Exception, string> failureMapping = e => e.Message;
     Func<int, Record> successMapping = id => new Record{Id=id};

     Result
          .Failure<Exception, int>(new Exception("Failed to get Id."))
          .BiMap(failureMapping, successMapping); // Result.Failure<string, Record>("Failed to get Id.")

     Result
          .Success<Exception, int>(5)
          .BiMap(failureMapping, successMapping); // Result.Success<string, Record>(new Record{Id=5})

## AndThen
**Signature:** `Func<TSuccess, Result<TFailure, V> -> Result<TFailure, V>`

If Result is a Success, then the value is passed to the _binder_ function. If the Result is a Failure, then _binder_ is never called and Failure is returned

    private IResult<Exception, int> PossibleDivide(int a, int b)
    {
        if (b == 0) return Result.Failure<Exception, int>(new ArgumentException("b cannot be 0."));
        return Result.Success<Exception, int>(a/b);
    }
    private IResult<Exception, double> PossibleSquareRoot(int a)
    {
        if (a < 0) return Result.Failure<Exception, double>(new ArgumentException("a cannot be negative"));
        return Result.Success<Exception, double>(Math.Sqrt((double)a));
    }
    PossibleDivide(18, 2)    // returns Result.Success<Exception, int>(9);
        .AndThen(x => PossibleSquareRoot(x)) // returns Result.Success<Exception, double>(3.0)

    PossibleDivide(5, 0)     // returns Result.Failure<Exception, int>(ArgumentException("b cannot be 0."))
        .AndThen(x => PossibleSquareRoot(x)); // is never called because Result is a Failure

    PossibleDivide(10, -5)   // returns Result.Success<Exception, int>(-2)
        .AndThen(x => PossibleSquareRoot(x)); // is called, but returns Result.Failure<Exception, double>(ArgumentException("a cannot be negative")) since the value before was negative          

## Do
**Signature:** `Action<TFailure>, Action<TSuccess>`

This method allows you to handle the current state of Result. If the Result is a Success, then `Action<TSuccess>` is called. However, if the Result is a Failure, then `Action<TFailure>` is called.

    private Result<Exception, int> PossibleDivide(int a, int b)
    {
        if (b == 0) return Result.Failure<Exception, int>(new ArgumentException("b cannot be 0"))
        return Result.Success<Exception, int>(a/b);
    }
    PossibleDivide(4,0)
      .Do(
           ex => Console.WriteLine("Couldn't calculate the result due to error: " + ex.Message),
           result => Console.WriteLine("The result is " + result));  // Output: "Couldn't calculate the result due to error: b cannot be 0"

    PossibleDivide(4, 2)
        .Do(
            ex => Console.WriteLine("Couldn't calculate the result due to error: " + ex.Message),
            result => Console.WriteLine("The result is " + result)); // Output: "The result is 2"

## Match
**Signature:** `Func<TFailure, T> -> Func<TSuccess, T> -> Result<TFailure, TSuccess> -> T`

This method allows you to leave the Result context and work on the value specifically. If the Result is a Failure, then Match will call the onFailure function, otherwise the onSuccess function will be called. This function is typically used near the boundary of your application.

     Result.Success<Exception, int>(10)
           .Match(ex => ex.Message, num => num.ToString()); // "10"

     Result.Failure<Exception, int>(new Exception("Failure"))
           .Match(ex => ex.Message, num => num.ToString()); // "Failure"

## Apply
**Signature:** `Func<T1, T2, TSuccess> -> Result<TFailure, T1> -> Result<TFailure, T2> -> Result<IEnumerable<TFailure>, TSuccess>`
**Signature:** `Func<T1, T2, T3, TSuccess> -> Result<TFailure, T1> -> Result<TFailure, T2> -> Result<TFailure, T3> -> Result<IEnumerable<TFailure>, TSuccess>

This function allows you to call a function using Result parameters. If all the parameters are Success, then a Success with the function result will be returned. If one or more of the Results are Failures, then a Failure Result with all the errors combined will be returned.

     Func<int, int, int> add = (a, b) => a + b;
     // If both arguments are Success
     var first = Result.Success<Exception, int>(5);
     var second = Result.Success<Exception, int>(10);
     var result = Result.Apply(add, first, second); // Result<IEnumerable<Exception>, int>.Success(15);

     // If both arguments are Failures
     Func<string, IResult<Exception, int>> parseText = delegate(string s)
     {
          if (Int32.TryParse(s, out int value))
               return Result.Success<Exception, int>(value);
          else
               return Result.Failure<Exception, int>(new Exception("Couldn't parse " + s + " as a number."));
     }
     var first = parseText("kumquats");
     var second = parseText("platypus");
     var result = Result.Apply(add, first, second); 
     /* Result.Failure<IEnumerable<Exception>, int>
            (new List<Exception>
                  {
                       new Exception("Couldn't parse kumquats as a number"), 
                       new Exception("Couldn't parse platypus as a number.")
                  }); */

## Wrap
**Signature:** `Func<T> -> Result<Exception, T>`

This method allows you to wrap the call of a function into a Result. This is useful when working with functions that may return a value or would throw an exception and you can't modify the function. If calling the function succeeds, then `Result.Success(T)` is returned. Otherwise, `Result.Failure(exception)` is returned.

    int getNumber() => 2;
    Result.Wrap(getNumber); // Result.Success<Exception, int>(2);

    Record getRecord() => throw new Exception("Can't find the record");
    Result.Wrap(getRecord); // Result.Failure<Exception, Record>(Exception("Can't find the record"); 