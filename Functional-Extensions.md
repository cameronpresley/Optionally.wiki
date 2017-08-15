## WrapInOption

**Signature:** `Option<T>`

Wraps the function in an Option. If the function throws an Exception, then `None` is returned. Otherwise, the function result is returned wrapped in `Some`

     Func<int> throws = () => throw new Exception("failboat");
     throws.WrapInOption(); // Option.None<int>();

     Func<int> doesntThrow = () => 4;
     doesntThrow.WrapInOption(); // Option.Some<int>(4);

## WrapInResult

**Signature:** `Result<Exception, T>`

Wraps the function in a `Result`. If the function throws an Exception, then `Failure` is returned with the exception. Otherwise the function result is returned wrapped in `Success`.

     Func<int> throws = () => throw new Exception("failboat");
     throws.WrapInResult(); // Result.Failure<Exception, int>(new Exception("failboat");

     Func<int> doesntThrow () => 4;
     doesntThrow.WrapInResult(); // Result.Success<Exception, int>(4);
