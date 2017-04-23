<div align="center"><img src ="https://github.com/Fourth-Year-Functional-Programming/Racket-Countdown-Fourth-Year/blob/development/ExternalImages/byTheNumbers.jpg" width="700" height="250"/></div>

## Introduction 

This page will look at the number of permutations and combinations that can occur when creating a computer program to play the countdown number round. 

## Permutations

In the game, a list of 6 numbers is given and these numbers are used to calculate a number which tries to match a target number. When calculating permutations of the list you must take into account that __order__ matters. This means in a list of 6 numbers there are __720__ permutations, this can be calculated are follows

``` Racket
;  A 6 number list to represent the numbers you could find on countdown
(define p-list (list 1 2 3 4 25 50))

; Find all the permutations of a list with 6 numbers
; There are no duplicates
; There will be 720 permutations
; This is calculated as follows
; 6! / (6 – 6)!
; 720 / 1 = 720
(permutations p-list)
```

However, this program tries to solve the problem using Reverse Polish Notation. With this in mind, there are 5 operators to add to the list. This is going to increase the number of permutations exponentially, see the following

``` Racket
;  A 6 number list to represent the numbers you could find on countdown
(define p-list (list 1 2 3 4 25 50 '+ '- '/ '*))

; Find all the permutations of a list with 10 elements
; There are no duplicates
; There will be 3628800 permutations
; This is calculated as follows
; 11! / (11 – 11)!
; 39916800 / 1 = 39916800
(permutations p-list)
```

As you can see the number of permutations has gone up to a huge __39916800__. 

This number can be reduced though. A permutation that can work with Reverse Polish Notation must start with at least __2__ numbers and finish with at least __1__ operator. When creating a list of permutations with this specific start and end order, the number of permutations can be reduced to __5040__ which is a much more manageable number. 