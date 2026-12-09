

# 1. Packages
- Every Go program is made up of packages
- Programs start running in package main
- This program is using the packages with imports path `"fmt"` and `"math/rand"`
- By convention, the package name is the same as the last element of the import path. For instance `"math/rand"` package compromises file that begin with the statement `package rand`.
# 2. Imports
Example: 
```go
import (
	"fmt",  
	"math"
) // prefer

// or 

import "fmt"
import "math"
```
# 3. Exports
In Go, a name is exported if it begins with a capital letter. Example.
```go
import (
	"fmt",  
	"math"
)

fmt.Println(math.Pi)
// not
fmt.Println(math.pi)
```

# 4. Functions
## 4.1 Basic 
A function can take zero or more arguments. Notice that the type comes after the variable name. 

```go
func add(x int, y int) int {
	return x + y
}

// or 

func add (x, y int) int {
	return x + y
}
```

## 4.2 Multiple results
```go
func swap (x, y string) (string, string) {
	return y, x
}
```

## 4.3 Named return values

Go's return values maybe named. If so, they are treated as variable defined at the top of the function. These names should be used to document the meaning of the return values. A `return` statement without arguments returns the named return values. This's known as a "naked" return. 

Note: Naked return statements should be used only in the short functions, as with the example shown here. They can harm readability in the longer functions.

```go
func split(sum int) (x, y int) {
	x = sum * 4 / 9
	y = sum - x
	return
}

// it will return calculated "x, y"
```

# 5. Variables
## 5.1 Basic
The `var` statement declares a list of variables; as it function arguments lists, the type is last. A `var` statement can be at package or function level.

```go
package main

import "fmt"

var i, j int = 1, 2

func main() {
	var c, python, java = true, false, "no!"
	fmt.Println(i, j, c, python, java)
}
```
## 5.2 Short variable declarations
Inside a function, the `:=` short assignment statement can be used in place of a var declaration with implicit type. 

Outside a function, every statement begins with a keywords (`var`, `func`, and so on) and so the `:=` construct is not available.

```go

package main

import "fmt"

var x := 2 // not working

func main() {
	var i, j int = 1, 2
	k := 3
	c, python, java := true, false, "no!"

	fmt.Println(i, j, k, c, python, java)
}

```

# 6.  Data Types
## 6.1 Basic data type

```go
bool

string

int  int8  int16  int32  int64
uint uint8 uint16 uint32 uint64 uintptr

byte // alias for uint8

rune // alias for int32
     // represents a Unicode code point

float32 float64

complex64 complex128
```

The `int`, `uint`, and `uintptr` types are usually 32 bits wide on 32-bit system and 64 bits wide on the 64-bit systems. When you need an integer value you should use `int` unless you have a specific reason to use a sized or unsigned integer type

## 6.2 Zero values
Variable declared without an explicit initial value are given their *zero value*
The zero value is:
- `0` for numeric types
- `false` for the boolean type
- `""` (the empty string) for strings

## 6.3 Type conversions
The expression `T(v)` converts the value `v` to the type `T`
Some numeric conversions: 
```go
var i int = 42
var f float64 = float64(i)
var u uint = uint(f)

// or 
i := 42
f := float64(i)
u := uint(f)
```

Note: Go assignment between items of different type requires an explicit conversion. 

```go
var x, y int = 3, 4
var f float64 = math.Sqrt(x*x + y*y) // cannot use x * x + y * y (value of type int) as float64 value in argument to math.Sqrt
```

## 6.4 Type inference
When declaring a variable without specifying an explicit type (either by using the := syntax or var = expression syntax), the variable's type is inferred from the value on the right hand side. 

When the right hand side of the declaration is typed, the new variable is of that same type: 
```go
var i int

j := i // j is an int
```

But when the right hand side contains an untyped numeric constant, the new variable maybe an `int`, `float64`, or `complex128` depending on the precision of the constant: 
```go
i := 42 // int
f := 3.142 // float64
g := 0.867 + 0.5i // complex128
```

## 6.5 Constants
Constants are declared like variables, but with the `const` keyword
Constants can be character, string, boolean or numeric values
Constants can not be declared using the `:=` syntax

## 6.6 Numeric Constants
Numeric constants are high-precision values
An untyped constant takes the type needed by its context
We can use `needInt` or `needFloat` to print out the value

```go
const Big = 1 << 100 (1 * math.Pow(2, 100))
const Small = Big >> 99 (1 * math.Pow(2, 100 ) / math.Pow(2, 99))

fmt.Println(needFloat(Big))
```

# 7. Flow control
## 7.1 For
```go
sum := 0
for i := 0; i < 10; i++ {
	sum += i
}
```

Init and post statement are optional
```go
sum := 1
for ; sum < 1000; {
	sum += sum
}
```
 For is Go's "while"
```go
for sum < 1000 {
	sum += sum
}
```

Forever :)
```go
for {
}
```

## 7.2 If and else statement
### 7.2.1 If and else
```go
if x < 10 {
// do something
}
```

If with a short statements
```go
func pow(x, n, lim float64) float64 {
	if v := math.Pow(x, n); v < lim {
		return v
	}
	return lim
}
```

**Variables declared inside an if short statement are also available inside any of the `else` block**

```go
func pow(x, n, lim float64) float64 {
	if v := math.Pow(x, n); v < lim {
		return v
	} else {
		fmt.Printf("%g >= %g\n", v, lim)
	}
	// can't use v here, though
	return lim
}
```

### 7.2.2 Switch

Go's switch is like the one in another programing languages, except that Go only runs the selected case, not all the cases that follow. In effect, the `break` statement that is needed at the end of each case in those languages is provided automatically in Go. Another important difference is that Go's switch cases need not be constants, and the values involved need to be integers.

```go
func main() {
	fmt.Print("Go runs on ")
	switch os := runtime.GOOS; os {
		case "darwin":
			fmt.Println("macOS.")
		case "linux":
			fmt.Println("Linux.)
		default:
			fmt.Printf("%s.\n", os)
	}
}
```

Switch cases evaluate cases from top to bottom, stopping when a case succeeds.
```go
func main() {
	fmt.Println("When's Saturday?")
	today := time.Now().Weekday()
	switch time.Saturday {
	case today + 0:
		fmt.Println("Today.")
	case today + 1:
		fmt.Println("Tomorrow.")
	case today + 2:
		fmt.Println("In two days.")
	default:
		fmt.Println("Too far away.")
	}
}
```

Switch without a condition is the same as switch true

```go
func main() {
	t := time.Now()
	switch {
	case t.Hour() < 12:
		fmt.Println("Good morning!")
	case t.Hour() < 17:
		fmt.Println("Good afternoon.")
	default:
		fmt.Println("Good evening.")
	}
}
```

### 7.2.3 Defer
A defer statement defers the execution of a function until the surrounding function returns. The deferred call's arguments are evaluated immediately, but the function call is not executed until the surrounding function returns

```go
func main() {
	defer fmt.Println("world") // execute later
	
	fmt.Println("hello")
}
```

Stacking defers
Deferred function calls are pushed onto a stack. When a function returns, its deferred called are executed in last in first out order.

# 8. More Types
## 8.1 Pointers
A pointer holds the memory address of a value. The type `*T` is a pointer to a `T` value. Its zero value is `nil`
```go
var p *int
```

The `&` operator generates a pointer to its operand
```go
var i = 42
p := &i 
fmt.Println(p) // => Print out the memory address 
```

The `*` operator denotes the pointer's underlying value

## 8.2 Struct

### 8.2.1 Basic 
A `struct` is a collection of fields, we can access struct field by using a dot.

```go
type Vertex struct {
	X int
	Y int
}

func main() {
	v := Vertex{1, 2}
	v.X = 4
	fmt.Println(v.X)
}
```

### 8.2.2 Pointers to structs
Struct fields can be accessed through a struct pointer, to access the field `X` of a struct when we have the struct pointer `p` we could write (p).X. However that notation is cumbersome, so the language permits us instead of to write just `p.X`, without explicit dereference. 

```go
type Vertex struct {
	X int
	Y int
}

func main() {
	v := Vertex{1, 2}
	p := &v
	p.X = 1e9
	fmt.Println(v)
}
```


### 8.2.3 Struct literals

A struct literal denotes a newly allocated struct value by listing the values of its fields. You ca list just a subset of fields by using the `Name: ` syntax (And the order named fields is irrelevant). The special prefix `&`returns a pointer to the struct value.

```go
type Vertex struct {
	X, Y int
}

var (
	v1 = Vertex{1, 2} // has type Vertex
	v2 = Vertex{X: 1} // Y: 0 is implicit
	v3 = Vertex{}     // X:0 and Y:0
	p = &Vertex{1, 2} // has type *Vertex
)
```

## 8.3 Array

The type `[n]T` is an array of `n` values of type `T`
```go
var a [10]int 
```
The block code above declares a variable `a` as an array of ten integers
An array's length is part of its type, so arrays can not be resized. 

## 8.4 Slices

### 8.4.1 Basic

An array has fixed size. A slice, on the other hand, is a dynamically-sized, flexible view into the elements of an array. In practice, slices are much more common than arrays. 
The type `[]T` is a slice with elements of type `T`. 
A slice is formed by specifying two indices, a low and high bound, separated by a colon:
```go
a[low:hight]
```
This selects a half-open range which includes the first element, but excludes the last one. 
```go
a[1:4]
```

### 8.4.2 Slice are like reference to arrays

**A slice doesn't store any data, it just describes a section of an underlying array**. Changing the elements of the slice modifies the corresponding elements of its underlying array. Other slices that share the same underlying array will see those changes.

```go
names := [4]string{
	"John",
	"Paul",
	"George",
	"Ringo"
}

fmt.Println(names)

a := names[0:2]
b := names[1:3]

fmt.Printtln(a, b)

b[0] = "XXX"
fmt.Println(a, b)
fmt.Println(names)

```

### 8.4.3 Slice literals

A slice literal is like array without the length.
```go
[3]bool{true, true, false} // array literal
[]bool{true, true, false} // slice literal. It creates the same array like above, then builds a slice that references it
```

### 8.4.4 Slice defaults

When slicing, you may omit the high or low bounds to use their default instead
The default is zero for the low bound and the length of the slice for the high bound.
For the array
```go
var a [10]int
```
These slice expression are quivalent
```go
a[0:10]
a[:10]
a[0:]
a[:]
```


### 8.4.5 Slice length and capacity
A slice has both a *length* and a `capacity`.

The length of a slice is the number of elements it contains. 

The capacity of a slice is the number of elements in the underlying array, counting from the first element in the slice. 

The length and capacity of a slice `s` can be obtained using expression len(s) and cap(s).

You can extend a slice's length by re-slicing it, provided it has sufficient capacity.


```go
func main() {
	s := []int{2, 3, 5, 7, 11, 13}
	printSlice(s)

	// Slice the slice to give it zero length.
	s = s[:0]
	printSlice(s)

	// Extend its length.
	s = s[:4]
	printSlice(s)

	// Drop its first two values.
	s = s[2:]
	printSlice(s)
}

func printSlice(s []int) {
	fmt.Printf("len=%d cap=%d %v\n", len(s), cap(s), s)
}

/*
len=6 cap=6 [2 3 5 7 11 13] 
len=0 cap=6 []
len=4 cap=6 [2 3 5 7]
len=2 cap=4 [5 7] cap changed because we cut off first 2 elements. The cap always be counted from start to end. 
*/
```

### 8.4.6 Nil slices

The zero value of a slice is `nil`
A `nil` slice has a length and capacity of 0 and has no underlying array.

```go
func main() {
	var s[]int
	fmt.Println(s, len(s), cap(s))
	
	if s == nil {
		fmt.Println("nil!")
	}
}
```

### 8.4.7 Create a slice with make

Slices can be created with the build-in `make` function; this is how you create dynamically-sized arrays. 

The `make` function allocates a zeroed array and returns a slice refers to that array:
```go
a := make([]int, 5) // len(a) = 5

b := make([],int, 0, 5) // len(b) = 0, cap(b) = 5
// underlying array [0, 0, 0, 0, 0]

b = b[:cap(b)] // len(b) = 5, cap(b) = 5

b = b[1:] // len(b) = 4, cap(b) = 4
```


### 8.4.8 Slices of slices

Slices can contain any type, including other slices.
```go
board := [][]string{
	[]string{"_", "_", "_"},
	[]string{"_", "_", "_"}
}

board[0][0] = "X"
board[2][2] = "O"
```


### 8.4.9 Appending to a slice

It's common to append new elements to a slice.

```go
var s []int
printSlice(s)

// append works on nil slices.
s = append(s, 0)
printSlice(s)

// The slice grows as needed.
s = append(s, 1)
printSlice(s)

// We can add more than one element at a time.
s = append(s, 2, 3, 4)
printSlice(s)
fmt.Println(s[5])

/*
 * the final capacity is not 5. Ít can be 6 or 8. It depends on Go runtime. Slice capacity growth is run-time version-dependent.
 * Go uses a geometric growth algorithm inside the runtime. 
 * ADding 3 more elements. The current capacity (2) isn't enough for the new total 5 elements. Go needs to grow a slice, it calculates a "new capacity". For a small slice, it usually doubles the old capacity. However, if doubling isn't enough to hold the new elements (as in 2 x 2 = 4), Which is less than 5). it jumps to request size (5) and then rounds up to the next mallocGC siz class to be efficient with memory blocks. 
 * In Go 1.13 and later, for an `int` slice (8 bytes per element on 64-bit), the memory allocator finds that a 48 byte block is the best fit. 48 bytes / 8 bytes per int = 6
 * So that the len = 5, cap = 6
 */
```

### 8.4.10 Range
The `range` form of the for loop iterates over a slice or map
when ranging over a slice, two value are returned for each iteration. The first is the index, and the second is a **copy** of the element at that index.

```go
var pow = []int{1, 2, 4, 8, 16, 32, 64, 128}

func main() {
	for i, v := range pow {
		fmt.Printf("2**%d = %d\n", i, v)
	}
}
```

You can skip the index or value by assigning to `_`

```go
for i, _ := range pow
for _, v := range pow
```

If you only want the index, you can omit the second variable.
```go
for i := range pow
```

## 8.10 Maps

### 8.10.1 Basic 

A map maps keys to values.
The zero value of a map is `nil`. A `nil` map has no keys, nor can keys be added
The `make` function returns a map of the given type, initialized and ready for use.

```go
type Vertex struct {
	Lat, Long float64
}

var m map[string]Vertex

func main() {
	m = make(map[string]Vertex)
	m["Bell Labs"] = Vertex{
		12, -30
	}
}
```

Map literal are like struct literals, but the keys are required. If the top-level type is just a type name, you can omit it from the element of the literal.

```go
type Vertex struct {
	Lat, Long float64
}

var m = map[string]Vertex{
	"Bell Labs": {40.68433, -74.39967},
	"Google":    Vertex{37.42202, -122.08408},
}
```

### 8.10.2 Mutating Maps
Insert or update an element in map `m`:
```go
m[key] = elem
```

Retrieve an element:
```go
elem = m[key]
```
Delete an element
```go
delete(m, key)
```
Test that a key is present with a two-value assignment:
```go
elem, ok = m[key]
```

If `key` is in `m`, `ok` is `true`. If not, `ok` is `false`.

If `key` is not in the map, then `elem` is the zero value for the map's element type.

**Note:** If `elem` or `ok` have not yet been declared you could use a short declaration form:
```go
elem, ok := m[key]
```

## 8.11 Function values
Functions are values too. They can be passed around just like other values. Function values may be used as function arguments and return values. 

```go
func compute(fn func(float64, float64) float64) float64 {
	return fn(3, 4)
}

func main() {
	hypot := func (x, y float64) float64 {
		return math.Sqrt(x**x, y**y)
	}
	
	fmt.Println(hypot(5, 12))
	fmt.Println(compute(hypot))
	fmt.Println(math.Pow)
}
```

Go functions maybe closures. A closure is a function value that references variables from outside its body. The function may access and assign to the referenced variables; in this sense the function is "bound" to the variables.

```go
func adder() func(int) int {
	sum := 0
	return func(x int) int {
		sum += x
		return sum
	}
}

func main() {
	pos, neg := adder(), adder()
	for i := 0; i < 10; i++ {
		fmt.Println(
			pos(i),
			neg(-2*i),
		)
	}
}
```

# 9. Methods

## 9.1 Basic
Go doesn't have classes. However, you can define methods on types.

A method is a function with special receiver argument.

The receiver appears in its own argument list between the `func` keyword and the method name

```go
type Vertex struct {
	X, Y float64
}

func (v Vertex) Abs() float64 {
	return math.Sqrt(v.X* v.X + v.Y * v.Y)
}

func main() {
	v := Vertex{3, 4}
	fmt.Println(v.Abs())
}
```

**Method are function with a receiver argument**
```go

type Vertex struct {
	X, Y float64
}

func (v Vertex) Abs() float64 {
	return math.Sqrt(v.X * v.X + v.Y * v.Y)
}

func main() {
	v := Vertex{3, 4}
	fmt.Println(Abs(v))
}
```


You can declare a method on non-struct types, too. You can only declare a method with receiver whose type is defined in the same package as the method. You can not declare a method with a receiver whose type is defined in another package (Which include the build-in types such as int)

In this example, we define a `Rectangle` struct and a method `Area` within the same package

```go

type Rectangle struct {
	Width, Height float64
}

func (r Rectangle) Area() float64 {
	return r.Height * r.Width
}

func main() {
	rect := Rectangle{3, 4}
	fmt.Println("Area: ", rect.Area()) 
}
```

Handing built-in types (The Alias Trick)

```go
type MyString string 

func (s MyString) IsUpper() bool {
	return string(s) == strings.toUpper(string(s))
}

func main() {
	name := MyString("GEMINI")
	fmt.Println("Is it uppercase?", name.IsUpper()) // Output: true
}
```

Value vs Pointer Receiver

| Receiver Type    | Syntax            | Behavior                                                   |
| ---------------- | ----------------- | ---------------------------------------------------------- |
| Value Receiver   | `func (r T) ....` | Operates on a **copy** of the data. Original is unchanged  |
| Pointer Receiver | `func (r T) ....` | Operates on the **actual** memory. Can modify the original |
Common error scenario 

If you try to di this, the Go compiler will stop you

```go
import "time"

func (t time.Time) CustomFormat() string {
	return t.format("2006-01-02)
}
```

As I mentioned above you can not define a method for a type or struct on a difference package. You can wrap the external type in a local struct or create a local type alias as shown in the `MyString` example above.

## 9.2 Pointer receiver

| Receiver Type    | Syntax            | Behavior                                                   |
| ---------------- | ----------------- | ---------------------------------------------------------- |
| Value Receiver   | `func (r T) ....` | Operates on a **copy** of the data. Original is unchanged  |
| Pointer Receiver | `func (r T) ....` | Operates on the **actual** memory. Can modify the original |
```go
type Vertex struct {
	X, Y float64
}
	
func (v Vertex) Abs() float64 {
	return math.Sqrt(v.X * v.X + v.Y * v.Y)
}

func (v *Vertex) Scale(f float64) {
	v.X = v.X * f
	v.Y = v.Y * f
}

func main() {
	v := Vertex{3, 4}
	v.Scale(10) // Change the value under the pointer directly because of pointer receiver.
	fmt.Println(v.Abs()) // 50
}
```

For the statement, `v.Scale(5)`, even though `v`is a value and not a pointer, the method with the pointer receiver is called automatically. That is, as a convenience, Go interprets the statement `v.Scale(5)` as `(&v).Scale(5)` since the `Scale` method has a pointer receiver.

There are two reasons to use a pointer receiver. 
- Method can modify the value that its receiver points to
- Avoiding copying the value on each method call. This can be more efficient if the receiver is struct.

## 9.3 Interface
### 9.3.1 Basic 
An interface type is defined as set of method signatures. 
A value of interface type can hold any value that implements those methods

```go
type Abser interface {
	Abs() float64
}

type MyFloat float64 

func (f MyFloat) Abs() float64 {
	if f < 0 {
		return float64(-f)
	} 
	return float64(f)
}

type Vertex struct {
	X, Y float64
}

func (v *Vertex) Abs() float64 {
	return math.Sqrt(v.X * v.Y + v.Y * v.Y)
}

func main() {
	var a Abser
	f := MyFloat(-math.Sqrt2)
	
	a = f   // a MyFloat implements Abser
	a = &v  // a *Vertex implements Abser
	
	// In the following line, v is a Vertex (not *Vertex)
	// and does NOT implement Abser.
	a = v

	fmt.Println(a.Abs())
}

```

### 9.3.2 Interface are implemented implicitly
A type implements an interface by implementing its method. There is no explicit declaration of intent no "implements" keyword.
Implicit interface decouple the definition of an interface from its implementation, which could then appear in any package without prearrangement
```go
type Speaker interface {
	Speak() string
}

type Dog struct {}

// Implement the method (No "implements" keyword needed!)
func (d Dog) Speak() string {
	return "Woof!"
}

func main() {
	var s Speaker
	d := Dog{}
	
	s = d
	fmt.Println(s.Speak())
}

```

### 9.3.3 Interface values
Under the hood, interface values can be thought of as a tuple of a value a concrete type
```
(value, type)
```
An interface value holds a value of a specific underlying concrete type
Calling a method on an interface value executes the method of the same name on its underlying type. 
```go
type I interface {
	M()
}

type T struct {
	S string
}

func (t *T) M() {
	fmt.Println(t.S)
}
```

When you do this
```go
var i I
i = &T{"Hello"}
```
under the hood, the variable `i` now looks like this
- **Type**: `*main.T` 
- **Value**: `&{S: "Hello"}`
When you call `i.M()`, Go looks in the **Type** compartment to find the correct `M()` method to run, and then passes the `Value` compartment data to that method
### 9.3.4 Interface values with nil underlying values
If the concrete value inside the interface itself is nil, the method will be called with a nil receiver.
In some languages this would trigger a null pointer exception, but in Go it's common to write methods that gracefully handle being called with a nil receiver

Note that an interface value that holds a nil concrete value is itself non-nil


```go
type I interface {
	M()
}

type T struct {
	S string
}

func  (t *T) M() {
	if t == nil {
		fmt.Println("<nil>")
		return
	}
	fmt.Println(t.S)
}

func main() {
	var i I
	
	var t *T
	i = t
	describe(i)
	i.M()
	
	i = &T{"hello"}
	describe(i)
	i.M()
}

func describe(i I) {
	fmt.Printf("(%v, %T)\n", i, i)
}
```

### 9.3.5 Nil interface values
A nil interface value holds neither value nor concrete type. 

Calling a method on a nil interface is run-time error because there is no type inside the interface tuple to indicate which concrete method to call

```go
type I interface {
	M()
}

func main() {
	var i I
	describe(i)
	i.M()
}

func describe(i I) {
	fmt.Printf("(%v, %T)\n", i, i)
}
```

### 9.3.6 The empty interface

The interface type that specifies zero methods is known as the *empty interface* 
An empty interface may hold values of any type (Empty type implements at least zero methods.)

Empty interface are used by code that handles values of unknown type. 

```go
func main() {
	var i interface {}
	describe(i)
	
	i = 42
	describe(i)
	
	i = "hello"
	describe(i)
}
```


## 9.4 Type switches

A *type switch* is a construct that permits several type assertions in series.

A type switch is like a regular switch statement, but the cases in a type switch specify types (not values), and those values are compared against the type of the value held by the given interface value. 

```go
func do(i interface {}) {
	switch v := i.(type) {
		case int: 
			fmt.Printf("Twice %v is %v\n", v, v*2)
		case string:
			fmt.Printf("%q is %v bytes long\n", v, len(v))
		default:
			fmt.Printf("I don't know about type %T!\n", v)
	}
}

func main() {
	do(21)
	do("hello")
	do(true)
}

```

The declaration is a type switch has the same syntax as a type assertion `i.(T)` but the specific type `T` is replaced with the keyword `type`

# 10. Generic 

Go functions can be written to work on multiple types using the type parameters. The type parameters of a function appear between brackets, before the function's aguments.

```
func Index[T comparable](s []T, x T) int
```

This declaration means that `s` is a slice of any type `T` that fufills the built-in constraint comparable. `x` is also a value of the same type. 

`comparable` is a useful constraint that makes it possible to use the `==` and `!=` operators on values of the type. 

```go
func Index[T comparable](s []T, x T) int {
	 for i, v := range s {
		 if v == x {
			 return i
		}
	 }
	 return -1
}

func main() {
	si := []int{10, 20, 15, -10}
	fmt.Println(Index(si, 15))
	
	ss := []string{"foo", "bar", "baz"}
	fmt.Println(Index(ss, "hello"))
}
```


In addition to generic functions, Go also supports generic types. A type can be parameterized with a type parameter, which could be useful for implementing generic data structure.

```go
type List[T any] struct {
	next *List[T]
	val T
}

func main() {}
```

# 11. Concurrency 

## 11.1 Goroutines
A goroutine is a lightweight thread managed by the Go runtime.

```go
go f(x, y, z)
```

starts a new goroutines running

The evaluation of `f`, `x`, `y` and `z` happens in the current goroutine and the execution of `f` happens in the new goroutine

Goroutines run in the same address space, so access to shared memory must be synchronized. The `sync` package provides useful primitives, although you won't need them much in Go as there are others primitives


```go
func say(s string) {
	for i := 0; i < 5; i++ {
		time.Sleep(100 * time.Millisecond)
		fmt.Println(s)
	}
}

func main() {
	go say("world)
	say("hello")
}
```


## 11.2 Channels

Channels are a typed conduit through which you can send and receive values with the channel operator, `<-`

```go
ch <- v
v := <- ch
```

Like maps and slices, channels must be created before use
```go
ch := make(chan int)
```

Be default, sends and receives block until the other side is ready. This allows goroutines to synchronize without explicit locks or condition variables.

```go
func sum(s []int, c chan int) {
	sum := 0
	for _, v := range s {
		sum += v
	}
	
	c <- sum // send sum to c
}

func main() {
	s := []int {7, 2 8, -9, 4, 0}
	c := make(chan int)
	
	go sum(s[:len(s)/2], c)
	go sum(s[0, len(s)/2], c)
	x, y := <-c, <-c // receive from c
	
	fmt.Println(x, y, x + y)
}
```