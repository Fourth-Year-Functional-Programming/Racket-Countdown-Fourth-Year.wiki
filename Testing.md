<div align="center"><img src ="https://github.com/Fourth-Year-Functional-Programming/Racket-Countdown-Fourth-Year/blob/development/ExternalImages/TravisTesting.jpg"/></div>

## Introduction

At the start of the project, a testing repository was set up which uses the __Travis__ technology. The repository is contained in the same __organisation__ as this repository, this link will bring you to it https://github.com/Fourth-Year-Functional-Programming/Racket-Test_Repo. Due to the type of the project, setting up tests to check that the correct numbers and results were given seemed an important part of the project's development. 

## Finding Travis Support

Getting Travis set up was not that straight forward, especially as since official support for the Racket language has been removed. However, after extensive searching, I found a GitHub user who created a script to run Travis tests with Racket. The users' name is _Greg Hendershott_ and the link to the repository is https://github.com/greghendershott/travis-racket. This repository is still being updated but it seems to be updated infrequently with some changes made up to 3 years ago.

## Getting Travis Working

Travis is set up so that any pushes to master are automatically tested. The travis.yml file holds information for the tests. The whole repository is __cloned__  on to a virtual machine when you push to master and it is on that machine that the tests are run. A _shell_ script is also needed for the virtual machine as when the virtual machine clones the repository it installs racket as well. The shell script tells the virtual machine which versions to install. 

## Running Tests

The code that you push to master is tested against many different versions of racket, these include 
 ```- RACKET_VERSION=5.3.4
    - RACKET_VERSION=5.3.5
    - RACKET_VERSION=5.92
    - RACKET_VERSION=6.0
    - RACKET_VERSION=6.1
    - RACKET_VERSION=6.1.1
    - RACKET_VERSION=6.2
    - RACKET_VERSION=HEAD
    - RACKET_VERSION=RELEASE
```

Travis can't just test any code though, it needs to be told what it's testing. 

```
   (define (plus1 x)
     (add1 x))

   (define (minus1 x)
     (sub1 x))

   (module+ test
      (require rackunit)
        (check-equal? (plus1 1) 2)
        (check-equal? (minus1 1) 0))
```

The RacketUnit API is needed and within it you need to use the __check__ procedures to compare the __actual__ result with the __expected__ result. A link to the RacketUnit API is here http://docs.racket-lang.org/rackunit/

## Checking Your Tests

To get feedback on how your tests did you can go to the status page. When you set up an account with Travis you'll get access to a page which will tell if the test passed or failed in each of the different versions of Racket. The link to the status page is here https://travis-ci.org/getting_started. Travis will also email you the results of the tests with an example shown below.

<div align="center"><img src ="https://github.com/Fourth-Year-Functional-Programming/Racket-Countdown-Fourth-Year/blob/development/ExternalImages/TravisReport.png"/></div>



