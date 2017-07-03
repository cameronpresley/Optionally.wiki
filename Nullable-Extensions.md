## ToOption

**Signature:** `Option<T>`

Converts the Nullable to an Option. If the Nullable is null or does not have a value, then `None` is returned. Otherwise, the value will be returned as `Some`.

    new int?(2).ToOption() // Option<int>.Some(2)
    new int?().ToOption() // Option<int>.None()
    
