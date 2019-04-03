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
### ControlFlow
```swift
if (condition) {
    print("condition is true");
} else {
    print("condition is false");
}

switch distance { 
case 0:
   print("not a valid distance") 
case 1,2,3,4,5: 
   print("near")
default: 
   print("too far")
 }

//The where clause checks for additional conditions.
let myPoint = (1, -1)
switch myPoint {
   case let (x, y) where x == y:
      print("(\(x), \(y)) is on the line x == y")
   case let (x, y) where x == -y:
     print("(\(x), \(y)) is on the line x == -y")
   case let (x, y):
     print("(\(x), \(y)) is just some arbitrary point")
}

//while loop
while a < b {
   print(a)
   a+=1
}

//Repeat-While (similar to do-while loop)
repeat {
   x -= 1
} while x > 0

//for-in Loop
for index in 1...5 {
   print("\(index) times 5 is \(index * 5)")
}

```
#### Control Transfer
**continue**, **break**, **fallthrough**, and **return**
```swift
for num in 1...10 {
   if num%2 == 0 {
      continue
   }
   print(num)
}
```
In cases that require C-style fallthrough behavior, use the fallthrough keyword on a case-by-case basis
```swift
let myInt = 5
var desc = "The number \(myInt) is"
switch myInt {
   case 2, 3, 5, 7, 11, 13, 17, 19:
      desc += " a prime number, and also"
      fallthrough
   default:
     desc += " an integer."
}
print(desc)
```
### String
A string is an ordered collection of characters
```swift
let aString = "github"
var emptyString = "" // empty string literal
var anotherEmptyString = String() // initializer syntax

if emptyString.isEmpty {
   print("String is empty")
}

//concatenation
let string1 = "Hello"
let string2 = " World"
var welcome = string1 + string2 // welcome now equals "Hello World"
var msg = "Hi"
msg += " David" // msg is now "Hi David"

//Interpolation
let mult = 4
let message = "\(mult) times 1.5 is \(Double(mult) * 1.5)" // message is "4 times 1.5 is 6"

//Counting Characters
let someString = "I am learning with SoloLearn"
print("someString has \(someString.count) characters") // prints "someString has 28 characters"

//Compare string
let s1 = "We are alike"
let s2 = "We are alike"
if s1 == s2 {
   print("These two strings are equal")
}
```
Use the string's **hasPrefix** and **hasSuffix** methods to determine whether a string has a particular string prefix or suffix.

### Array
```swift
//create empty array
var someInts = [Int]()

// Initialize with default value
var fourDoubles = [Double](repeating: 0.0, count: 4) // create array 4 Double with same value 0.0

// Array Literal syntax [value 1, value 2, value 3]
var shoppingList: [String] = ["Bread", "Milk"]
//a shorter form:
var shoppingList = ["Bread", "Milk"] // Because of Swift's type inference so shoppingList's type is [String]

//Accessing
shoppingList.count // return number items of shoppingList array
shoppingList.isEmpty // return true if number items of shoppingList array = 0
```
#### Modifying array
```swift
// append an element
shoppingList.append("Flour")

// + array
shoppingList += ["Juice"]
shoppingList += ["Chocolate", "Cheese"]

// Accessing
var firstItem = shoppingList[0]

// Modifying an element
shoppingList[0] = "Two apples"
// replace elements at index 1,2,3 = 2 new values
shoppingList[1...3] = ["Bananas", "Oranges"]

// Insert an item into the array at a specified index
shoppingList.insert("Syrup", at: 0)

// Remove method allows you to remove an item from the array
let syrup = shoppingList.remove(at:0)
// Remove the final item from an array use removeLast
let apples = shoppingList.removeLast()
```
#### Iterating Over an Array
```Swift
//for-in loop
for item in shoppingList {
    print(item)
}

//use the enumerated() method to iterate over an array when you need the integer ndex for each item in addition to its value
for (index, value) in shoppingList.enumerated() {
    print("Item \(index + 1): \(value)")
}
```
### Set (Set<T>)
A set stores distinct values of the same type in a collection with no defined ordering.  
Used as an alternative to arrays when item order is not a concern or when you need to ensure that an item appears only once.
```swift
// initialize
var letters = Set<Character>()

// initialize literal
var names: Set<String> = ["David", "Susan", "Robert"]
//or can remove generic
var names: Set = ["David", "Susan", "Robert"]
```
#### Access & Modifying
```swift
var names: Set = ["David", "Susan", "Robert"]
// Add an element
names.insert("Paul")

// Check exist
names.contains("James") // Return false

// Remove 
names.remove("Susan")
// Remove All
names.removeAll()
```
#### Iterating Over a Set
```swift
for name in names {
   print("\(name)")
}

//use the sorted() method to iterate over the values of a set in a specific order.
for name in names.sorted() {
   print("\(name)")
}
```
#### Set Operations
* The **intersection** method creates a new set, with only the values common to both sets.
* The **symmetricDifference** method creates a new set with values in either set, but not both.
* The **union** method creates a new set with all of the values in both sets.
* The **subtracting** method creates a new set with values not in the specified set.
Example combine 2 sets
```swift
let oddDigits: Set = [1, 3, 5, 7, 9]
let evenDigits: Set = [0, 2, 4, 6, 8]
oddDigits.union(evenDigits).sorted() // [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```
#### Set membership and equality
* "is equal" operator (==): Determines whether two sets contain all of the same values.
* isSubset(of: ) method: Determines whether all of the values of a set are contained in the specified set.
* isSuperset(of: ) method: Determines whether a set contains all of the values in a specified set.
* isStrictSubset(of: ) or sStrictSuperset(of: ) method: Determines whether a set is a subset or superset of, but not equal to, a specified set.
* isDisjoint(with: ) method: determines whether two sets have any values in common.

### Dictionary (Dictionary<Key, Value>)
The shorthand form for the type of a dictionary is [Key: Value].
```swift
// initialize
var airports = [Int: String]()

//Literal
var airports: [String: String] = ["TOR": "Toronto", "NY": "New York"]
//Or shorthand
var airports = ["TOR": "Toronto", "NY": "New York"]
```
#### Access
```swift
// retrieve a value for a particular key
let airportName = airports["NY"] //If the value for the requested key does not exist, Swift returns a value of nil.

// change value for a key
airports["LHR"] = "London"
airports["LHR"] = "London Heathrow"// the value for "LHR" has been changed

// use updateValue method as an alternative to subscripting when setting or updating a key's value
let oldValue = airports.updateValue("New York", forKey: "NY") // updateValue returns the old value after performing an update

// Remove a key-value pair from a dictionary by assign nil to a key.
airports["APL"] = nil
// Alternatively, the removeValue(forKey: ) method removes a key-value pair from a dictionary
// if the pair exists, and returns the removed value. nil is returned if no value exists.
if let removedValue = airports.removeValue(forKey: "NY") {
   print("The removed airport's name is \(removedValue).")
} else {
   print("The airports dictionary does not contain a value for NY.")
}
```
#### Iterating Over a Dictionary
```swift
// use for-in loop
for (airportCode, airportName) in airports {
   print("\(airportCode): \(airportName)")
}

// accessing a dictionary's keys and values properties will retrieve an iterable collection of the dictionary's keys or values.
for airportCode in airports.keys {
   print("Airport code: \(airportCode)")
}
 
for airportName in airports.values {
   print("Airport name: \(airportName)")
}
```
* use the sort() method on the dictionary's keys or values property to iterate over the keys or values in a specific order.

### Functions
In Swift, every function has a type that contains the function's parameter types and return type. 
```swift
func sayHello(personName: String) -> String {
   let greeting = "Hello, " + personName + "!"
   return greeting
}
print(sayHello(personName: "David"))

// multiple input params
func rangeLength(start: Int, end: Int) -> Int {
   return end - start
}
print(rangeLength(start: 2, end: 7)) // prints "5"

//without params
func sayHelloWorld() -> String {
   return "Hello, world"
}

//without return value
func sayHi(name: String) {
   print("Hi, \(name)!")
}
// actually it does return a special type Void

//multiple return value
func minMax(array: [Int]) -> (min: Int, max: Int) {
   var currMin = array[0]
   var currMax = array[0]
   for value in array[1..<array.count] {
      if value < currMin {
        currMin = value
      } else if value > currMax {
         currMax = value
      }
   }
   return (currMin, currMax) 
}
//The minMax function returns a tuple containing two Int values
//The values are labeled min and max, to facilitate easy access when querying the function's return value.
let bounds = minMax(array: [4, -4, 1, 88, 7, 42])
print("min is \(bounds.min) and max is \(bounds.max)")// prints "min is -4 and max is 88"
```
#### External Parameter Names
```swift
func someFunc(externalName localName: Int) {
    // function can use localName
}
```
Example:
```swift
func sayHello(to p1: String, and p2: String) -> String {
   return "Hello \(p1) and \(p2)!"
}
print(sayHello(to: "Tom", and: "Jerry"))
// prints "Hello Tom and Jerry!"
```
#### Default parameter value
```swift
func someFunction(p1: Int = 12) {
   // the default value of p1 is 12
}
someFunction(p1: 6) // p1 is 6
someFunction() // p1 is 12
```
#### Variadic Parameters
Variadic parameters indicate that the number of input values of a specified type passed to the parameter can vary.
```swift
func arithmeticMean(numbers: Double...) -> Double {
   var total: Double = 0
   for number in numbers {
     total += number
   }
   return (total / Double(numbers.count))
}
```
Note: **One variadic parameter is allowed per function**. The variadic parameter must always be the last parameter in the list, to ensure clarity when calling the function with multiple parameters.

#### In-Out Parameters
* Function parameters are constants by default.
* If we want a function to modify a parameter's value, and we want those changes to persist after the function call has 
ended, define that parameter as an in-out parameter instead.
* An in-out parameter cannot be assigned a default value. A variadic parameter cannot be marked as inout.
```swift
func swapInts(a: inout  Int, b: inout  Int) {
   let tempA = a
   a = b
   b = tempA
}
var someInt = 3
var anotherInt = 107
swapInts(a: &someInt, b: &anotherInt)
//An ampersand (&) that is inserted directly before a variable's name when it's passed as an argument to an inout parameter, indicates that the variable can be modified by the function
```

### Closures
* A Closure is a self-contained block of functionality that can be passed around and used in our code.
* Closure expression syntax can use constant parameters, variable parameters, and inout parameters, but default values cannot be used. Variadic parameters can be used if you name them and make sure that it's placed last in the parameter list.

#### Closure expressions
`{ (parameters) -> return type in
   statements
}`

Sample usage: **sorted**()
```swift
//how a func work with
func backwards(s1: String, s2: String) -> Bool {
   return s1 > s2
}
let names = ["Cc", "Aa", "Ee", "Bb", "Dd"]
var reversed = names.sorted(by: backwards)

//how a closure work with
let names = ["Cc", "Aa", "Ee", "Bb", "Dd"]
var reversed = names.sorted(by: { (s1: String, s2: String) -> Bool in
   return s1 > s2
})
//or in a shorthand
reversed = names.sorted(by: { s1, s2 in return s1 > s2 } )
//Single-expression closures can implicitly return the result of their single expression
reversed = names.sorted(by: { s1, s2 in s1 > s2 } )

//Shorthand Argument Names
//These argument names can be used to refer to the values of the closure's arguments, with the names $0, $1, $2, and so on.
reversed = names.sorted(by: { $0 > $1 } )

//There's actually an even shorter way to write the closure expression above.
reversed = names.sorted(by: >)

```

### Tuples
Tuples group multiple values into a single, compound value. The values within a tuple can be of any type and do not have to share a common type.
```swift
//this tuple is of type (Int, String).
let error = (404, "Not Found")

// access tuple
let error = (404, "Not Found")
let (statusCode, statusMessage) = error
print("The status code is \(statusCode)")
print("The status message is \(statusMessage)")

//or
print("The status code is \(error.0)")
print("The status message is \(error.1)")

//When you define a tuple, we have the opportunity to name its individual elements.
//We can then use the element names to access the values of those elements:
let http200Status = (statusCode: 200, description: "OK")
print("The status code is \(http200Status.statusCode)")
print("The status message is \(http200Status.description)")
```

### Enumerations
```swift
enum Compass {
  case North
  case South
  case East
  case West
}

// Multiple member values can appear on a single line
enum Planet {
  case Mercury, Venus, Earth, Mars, Jupiter
}

var direction = Compass.West
```

### Class & Structure
```swift
struct Resolution {
   var width = 0
   var height = 0
}

class VideoMode { 
   var resolution = Resolution()
   var interlaced = false
   var frameRate = 0.0
}
var aVideoMode = VideoMode()
var aResolution = Resolution()
//accessing property
print("The width is \(aResolution.width)")
print(aVideoMode.resolution.width)

//assign property
aVideoMode.resolution.width = 1280

//All structures have an automatically-generated memberwise initializer
let vga = Resolution(width: 640, height: 480)

```
#### Structures are Value Types
```swift
let hd = Resolution(width: 1920, height: 1080)
var cinema = hd
// hd and cinema now have the same width and height, behind the scenes they are two completely different instances.
cinema.width = 2048
print("hd is still \(hd.width) pixels wide") // prints "hd is still 1920 pixels wide"
//The same behavior is true of enumerations.
```

#### Class are reference types
```swift
let tenEighty = VideoMode()
tenEighty.resolution = hd
tenEighty.interlaced = true

let alsoTenEighty = tenEighty
alsoTenEighty.interlaced = false
// tenEighty and alsoTenEighty refer to the same VideoMode instance
```
**Identity Operators**
You may need to determine whether two constants or variables refer to the same instance of a class. To accomplish this, Swift provides the following identity operators:
**Identical to (===)**
**Not identical to (!==)**
```swift
if tenEighty === alsoTenEighty {
 print("Same")
}
```
#### When use struct
1. The structure's primary purpose is to encapsulate a few relatively simple data values.
2. It is reasonable to expect that the encapsulated values will be copied rather than referenced when you assign or pass around an instance of that structure.
3. Any properties stored by the structure are themselves value types, which you would also expect to be copied, as opposed to being referenced.
4. It is not necessary for the structure to inherit properties or behavior from another existing type.
_Swift's **String**, **Array**, and **Dictionary** types are implemented as structures._

### Property
#### const Properties
```swift
let height:Int 
```
#### Lazy Stored Properties  
A lazy stored property's initial value is not calculated until the first time it is used.
```swift
lazy var importer = DataImporter()
```
Lazy properties are useful when a property's initial value is dependent on outside factors, the values of which are not known until after an instance's initialization is complete; or when the initial value for a property requires complex or computationally expensive setup that should not be performed unless or until it is needed.  
You must always declare a lazy property as a variable, using the var keyword, because its initial value might not be retrieved until after the completion of instance initialization. Constant properties must always have a value before initialization completes, and therefore cannot be declared as lazy.  

#### Computed Properties
```swift
struct Point {
   var x = 0.0, y = 0.0
}
struct Shape {
   var origin = Point()   
   var center: Point {
     get {
       return Point(x: origin.x/2 , y: origin.y/2)
     }
     set(newCenter) {
       origin.x = newCenter.x/2
       origin.y = newCenter.y/2
     }
     //or other shorthand set
     set {
      origin.x = newValue.x/2
      origin.y = newValue.y/2
     }
   }
}
```
#### Property Observers
```swift
class StepCounter {
 var totalSteps: Int = 0 {
   willSet(newSteps) {
     print("About to set totalSteps to \(newSteps)")
   }
   didSet {
     if totalSteps > oldValue  {
       print("Added \(totalSteps - oldValue) steps")
     }
   }
 }
}
```
#### Type Properties
```swift
class SomeClass {
   static var storedProp = "Some value."
   static var computedProp: Int {
      return 42
   }
}
print(SomeClass.storedProp) 
```

### Method
Methods are functions that are associated with a particular type. Classes, structures, and enumerations can all define instance methods.  
Instance methods are functions that belong to instances of a particular class, structure, or enumeration. Instance methods have exactly the same syntax as functions:  
* The self Property
```swift
func increment() {
   self.count+=1
}
```
* Modifying Value Types
Structures and enumerations are value types. By default, the properties of a value type cannot be modified from within its instance methods.  
The mutating keyword is added to the method's definition so it can modify its properties.  
You cannot call a mutating method on a constant of structure type, because its properties cannot be changed.  
```swift
struct Point {
   var x = 0.0, y = 0.0
   mutating func moveByX(dX: Double, dY: Double) {
     x += dX
     y += dY
   }
}
```
* Type Methods
```swift
class SomeClass {
   static func someTypeMethod() {
      // type method implementation goes here
   }
}
SomeClass.someTypeMethod()
```

### Subscripts
```swift
struct TimesTable {
   let multiplier: Int
   subscript(index: Int) -> Int {
      return multiplier * index
   }
}
let threeTimesTable = TimesTable(multiplier: 3)
print(threeTimesTable[5]) // prints "15"
```
sample
```swift
struct Matrix {
  let rows: Int, columns: Int
  var grid: [Double]
  init(rows: Int, columns: Int) {
     self.rows = rows
     self.columns = columns
     grid = Array(repeating: 0.0, count: rows * columns)
  }
  subscript(row: Int, column: Int) -> Double {
     get {
        return grid[(row * columns) + column]
     }
     set {
        grid[(row * columns) + column] = newValue
     }
  }
}

//construct a matrix
var matrix = Matrix(rows: 2, columns: 2)

//usage subscripts
matrix[0, 1] = 1.5
matrix[1, 0] = 3.2
```

### Inheritance
```swift
class Vehicle {
  var currentSpeed = 0.0
  var desc: String {
    return "traveling at \(currentSpeed) mph"
  }
  func makeNoise() {
    // do nothing
  }
}

class Bicycle: Vehicle {
   var hasBasket = false
}
```
* Overriding
```swift
class Train: Vehicle {
   override func makeNoise() {
     print("Choo Choo")
   }
}
```
Prevent a method, property, or subscript override by marking it as final  
You can mark an entire class as final by placing the final modifier before the class keyword in its class definition (final class).

### Initialization
#### In its simplest form,
```swift
struct Fahrenheit {
   var temp: Double
   init() {
     temp = 32.0
   }
}
var f = Fahrenheit()
```
#### initialize with params
```swift
struct Celsius {
  var tempInCelsius: Double
  init(fromFahrenheit fahrenheit: Double) {
    tempInCelsius = (fahrenheit - 32.0) / 1.8
  }
  init(fromKelvin kelvin: Double) {
    tempInCelsius = kelvin - 273.15
  }
}
let boilingPoint = Celsius(fromFahrenheit: 212.0)
let freezingPoint = Celsius(fromKelvin: 273.15)
```
When you assign a default value to a stored property, or set its initial value within an initializer, the value of that property is set directly, without calling any property observers.  

#### Initializers
In the case of structure types that have no defined custom initializers, Swift automatically provides a memberwise initializer  
```swift
struct Size {
  var width = 0.0, height = 0.0
}
let twoByTwo = Size(width: 2.0, height: 2.0)
```
#### Required Initializers
Write the required modifier before the definition of a class initializer to indicate that every subclass of the class must implement that initializer:
```swift
class SomeClass {
   required init() {
     // initializer implementation goes here
   }
}
```
You must also insert the required modifier before every subclass implementation of a required initializer.  
```swift
class SomeSubclass: SomeClass {
   required init() {
     // subclass implementation goes here
   }
}
```

### Deinitialization
A deinitializer is called immediately before a class instance is deallocated, and is useful when you work with your own resources.
```swift
deinit {
   // perform the deinitialization
}
```