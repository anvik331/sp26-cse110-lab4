#Part 2 

## Question 1

Line 12 will print 3 because i is declared in the loop by var, so it can be accessed outside the loop.

## Question 2

Line 13 will print 150 beacuse discountedPrice is declared in the loop by var, so it can be accessed outside the loop. 300 * 0.5 = 150

## Question 3

Line 14 will print 150 because finalPrice is declared in the loop by var, so it can be accessed outside the loop. 300 * 0.5 = 150 is the last price.

## Question 4

The function will return [50, 100, 150] because the prices = [100,200,300], and the discount is 0.5, so each multiply 0.5, get the answer [50,100,150]

## Question 5

This will be an error because i is defined using let, and since `let` has block scope,it's not accessible outside the loop.

## Question 6 

This will be an error because discountedPrice is defined using let inside the loop which, and since let has a block scope, it's not accessible outsode the loop.

## Question 7

This will print 150 because finalPrice is declared outside the for loop. So it won't be an error.

## Question 8

The function will return [50,100,150] because discounted is declared outside the loop, and the prices = [100,200,300], and the discount is 0.5, so each multiply 0.5, get the answer [50,100,150]. 

## Question 9

This will be an error because i is declared with let inside the for loop, so outside the loop i is not defined.

## Question 10

This function will print 3 beacause the array has 3 elements. And length is declared outside the loop.

## Question 11

This function will return  [50,100,150] because discounted is defined outside the loop, so it won't be an error. 

## Question 12 A

student.name

## Question 12 B

student['Grad Year']

## Question 12 C

student.greeting()

## Question 12 D

student['Favorite Teacher'].name

## Question 12 E

student.courseLoad[0]

## Question 13 A

'3' + 2 = '32' , because + with a string does string concatenation

## Question 13 B

'3' - 2 = 1 , because - only works on math substraction

## Question 13 C

3 + null = 3, in math null is 0

## Question 13 D

'3' + null = '3null', '3' is a string, so it's string concatenation

## Question 13 E

true +  3 = 4, in math true converts to 1

## Question 13 F

false + null = 0, false and null both converts to 0

## Question 13 G

'3' + undefined = '3undefined', '3' is a string so it does string concatenation

## Question 13 H

'3' - undefined = NaN, because - means doing math substraction, but undefined will will become NaN

## Question 14 A

'2' > 1  true, because 2 will convert to number 2, so 2 > 1 = true

## Question 14 B

'2' < '12' false, because '2', '12' are both string, so compares them alphabetically. And it comapres the first character so '2' > '1'

## Question 14 C

2 == '2' true, it convert '2' to 2, so it's true

## Question 14 D

2 === '2' false, because === checks the value and the type, 2 is a number but '2' is a string

## Question 14 E

true == 2 false, because == converts true 1, so it's false

## Question 14 F

true === Boolean(2) true, because Boolean(2) also means true, so true = true

## Question 15

The '==' operator checks the two values are the same after allowing JavaScript to convert their types.
The '===' operator will check both the value and the types.

## Question 17

The result will be [2,4,6], because the function call is modifyArray([1,2,3],doSomething), and soSomething multiply each number by 2. So the returned array is [2,4,6]

## Question 19

1
4
3
2


  
