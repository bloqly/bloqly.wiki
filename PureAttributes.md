# Pure Attributes

Smart contracts are critical pieces of code, which should be simple to write and test.

While serious development is going on these days in the area of formal code verification, the Pure Attributes idea is about using existing and widely accepted in industry approaches of functional programming.

What if a smart contract is possible to represent as a function with no side effects,
so that it is easy to test and to reason about? How could it possibly work?

Lets do some prototyping and create a function which could act as a very simplified smart contract code for some imaginary cryptocurrency token.

```JavaScript
function transfer(caller, callee, amount) {
    var callerAmount = getAttribute(caller, 'amount');
    var calleeAmount = getAttribute(callee, 'amount');

    // amount boundaries check is skipped here
    // for the sake of simplicity
    updateAttribute(caller, 'amount', callerAmount - amount);
    updateAttribute(callee, 'amount', calleeAmount + amount);
}
```

The `getAttribute` and `updateAttribute` are system built in functions, responsible for retrieving and updating user information, associated with this smart contract. We are particularly interested in `updateAttribute`, which represents a side effect taking place in our `transfer` function.

How cold we get rid of it, so that there are no changes to the system state inside the functin's body? Lets try to write new version of this code.

```JavaScript
function transfer(caller, callee, amount) {
    var callerAmount = getAttribute(caller, 'amount');
    var calleeAmount = getAttribute(callee, 'amount');

    return [
        {
            target: caller,
            name: 'amount',
            value: callerAmount - amount
        },
        {
            target: callee,
            name: 'amount',
            value: calleeAmount + amount
        }
    ];
}
```

What have we done here and what does it mean:

```JavaScript
{
    target: callee,
    name: 'amount',
    value: calleeAmount - amount
}
```

We have got our function executed and returned the results of calculations, which says:
_Set attribute with name **amount** of target address **callee** to value **calleeAmount - amount**_

Implemented in functional language:

```Elm
transfer : String -> String -> Int -> List Attribute
transfer caller callee amount =
    let
        callerAmount =
            getAttribute caller "amount"

        calleeAmount =
            getAttribute callee "amount"
    in
        [ { target = caller, name = "amount", value = callerAmount - amount }
        , { target = callee, name = "amount", value = calleeAmount + amount }
        ]
```

TBC

...