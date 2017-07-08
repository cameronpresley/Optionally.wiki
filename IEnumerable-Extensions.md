## TryFirst

**Signature:** `Option<T>`

Returns the first element in the enumerable wrapped up in an Option. If the enumerable is empty, `None` is returned. Otherwise, the first element is returned as `Some`. Throws if the enumerable is null.

    new List<string>().TryFirst() // Option.No<string>()
    new List<int>{1, 2, 3}.TryFirst() // Option.Some(1);

## TryFirst

**Signature:** `Func<T, bool> -> Option<T>`

Returns the first element that matches the _filter_ function. If the enumerable is empty, then `None` is returned. Otherwise, the first element is returned as `Some`. Throws if the filter function or the enumerable is null

    new List<int>{1, 3, 5}.TryFirst(x => x%2 == 0) // Option.No<int>()
    new List<int>{1, 2, 5).TryFirst(x => x%2 == 0) // Option.Some(2)