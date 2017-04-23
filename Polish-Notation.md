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

<div align="center"><img src ="https://github.com/Fourth-Year-Functional-Programming/Racket-Countdown-Fourth-Year/blob/development/ExternalImages/ReversePolishNotation.png"/></div>

Info here