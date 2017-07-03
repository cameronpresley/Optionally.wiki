## TryFirst

**Signature:** `Option<T>`

Returns the first element in the enumerable wrapped up in an Option. If the enumerable is null or empty, then `None` is returned. Otherwise, the first element is returned as `Some`

    new List<string>().TryFirst() // Option<string>.None()
    ((List<string>)null).TryFirst() // Option<string>.None()
    new List<int>{1, 2, 3}.TryFirst() // Option<int>.Some(1);

## TryFirst

**Signature:** `Func<T, bool> -> Option<T>`

Returns the first element that matches the _filter_ function. If the enumerable is null or empty, then `None` is returned. Otherwise, the first element is returned as `Some`

    new List<int>{1, 3, 5}.TryFirst(x => x%2 == 0) // Option<int>.None()
    new List<int>{1, 2, 5).TryFirst(x => x%2 == 0) // Option<int>.Some(2)
    ((List<int>)null).TryFirstx => x%2 == 0) // Option.None()