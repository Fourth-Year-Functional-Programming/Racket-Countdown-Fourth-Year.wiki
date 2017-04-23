## Introduction

The method used in this program to solve the countdown numbers game was Reverse Polish Notation. RPN evaluates problems by using a __stack__ that puts and takes numbers from. An example of how RPN would add numbers is below

```
Add two numbers together in Reverse Polish Notation

(5 6 +)

This will evaluate to 11
```
However doing this with the Racket language is not straightforward as Racket evaluates numbers the opposite way. An example of how racket would evaluate the same problem is below

```
Add two numbers together in Racket

(+ 5 6)

This will evaluate to 11
```

## How Reverse Polish Notation Works

Reverse Polish Notation stores calculations __postfix__  compared to a more traditional __infix__. It can do this as it uses a stack to store the numbers it encounters and when it finds an operator it takes the top two number from the stack and performs the calculation required. It then puts this number back onto the top of the stack and repeats this process until there is only one number left which is the final answer.
<br>

<div align="center"><img src ="https://github.com/Fourth-Year-Functional-Programming/Racket-Countdown-Fourth-Year/blob/development/ExternalImages/ReversePolishNotation.png"/></div>

<br>
As you can see in the image above the first 3 numbers 3, 10 and 5 are __put__ into the stack. The fourth item that's encountered is the + operator, this then tells the top 2 numbers to come off the stack and be evaluated by this operator. The answer here is 15 and this number is put back on top of the stack. The process is repeated until there is only one number left which in this case is 45.

## Why Use Reverse Polish Notation

Reverse Polish Notation does not need to use parentheses which is a benefit as fewer operations are needed for calculations. In this project, using RPN allowed the number of permutations of the number list to be lowered to a much more manageable size. More information can be found on this on the __By The Numbers__ page, click link to go there https://github.com/Fourth-Year-Functional-Programming/Racket-Countdown-Fourth-Year/wiki/By-the-numbers
