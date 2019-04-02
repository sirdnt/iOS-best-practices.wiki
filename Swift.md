## Swift 4 fundamentals
**Swift** combines the best of C and Objective-C.

## Basic
```swift
// this is a comment
/* this is also a comment, 
but written over multiple lines */

let one = 1 //Declare a constant using the let keyword.
var myVariable = 42


print("Hello, world!")
print("The value is \(myVariable)") //To print the value of a variable inside a text
print(myVariable) // Printing only the variable value

var welcomeMsg: String //Type annotations ensure that your code is clear 
var red, green, blue: Double // It's possible to define multiple related variables of the same type

let pi = 3.14159 //Double not Float 

```

### Operators
An operator is a special symbol or phrase used to check, change, or combine values. 
Operators are unary, binary, or ternary:
* Unary Operator: Has a single target (-a). A unary prefix operator is placed before the target (!b).
* Binary Operator: Has two targets (4 + 5) and is infixed, appearing between the two targets.
* Ternary Operator: Has three targets. Like C, Swift has one ternary operator, the ternary conditional operator (a ? b : c).
`gender == 0 ? print("male") : print("female")`
#### Assignment Operator (=)
#### Arithmetic Operators (+)(-)(*)(/)
`"Hello, " + "world"  // equals "Hello, world"`
#### Remainder Operator (a % b)
#### Compound Operators +,-,*,/ combine with =
`a += 2 // equals a = a+2`
#### Comparison Operators
Equal to (a == b)  
Not equal to (a != b)  
Greater than (a > b)  
Less than (a < b)  
Greater than or equal to (a >= b)  
Less than or equal to (a <= b)  
#### Range Operators
```swift
1...4 //1, 2, 3, 4
1..<4 //1, 2, 3
```
#### Logical Operators
Logical **NOT** operator (!a): Inverts a Boolean value so that true becomes false and false becomes true.  
Logical **AND** operator (a && b): Creates logical expressions in which both values must be true for the overall expression to be true.  
Logical **OR** operator (a || b): An infixed operator made from two adjacent pipe characters. It creates logical expressions in which only one of the two values has to be true for the overall expression to be true.  

### Optional
Optionals are used in situations in which a value may be absent. 
```Swift
var myCode: Int? = 404
//We set an optional variable to a valueless state by assigning it the special value nil:
myCode = nil

// someMsg is automatically set to nil
var someMsg: String?
```

