# PROBLEM ZERO

## Description of the problem

A number is a perfect square, or a square number, if it is the square of a positive integer.

For example, 25 is square number because 5² = 5 x 5 = 25; it is also an odd square.

The first 5 square numbers are: 1, 4, 9, 16, 25, and the sum of the odd squares is 1 + 9 + 25 = 35.

Among the first `[random_number]` (in my case: 288,000) square numbers, what is the sum of all the odd squares?

## Train of Taught

### Breaking down the problem:

1. I need to find out how to obtain the square numbers.
2. Once I have the square numbers, I need them to filter from those who are even `[number // 2 == 0]` and odd `[number // 2 =! 0]`
3. When I have all de odd numbers, just sum it.

### Step 1: Obtaining the square numbers.

I choose to write in C for two reasons: **a)** Is the most basic (not assembler) language to write an Operating System, in order to be able to debbug it, I need to practice. **b)** It doesn't have all the marvelous functions that comes with Python and others, so it's necessary to think down to the bottom of the problem.

With that say so, let's begin.

We usually think or use square(s) functions to find the square of a number, something like: 5 x 5 = 25. We need to think the square root of a number, and we need to think and comparing if is an integer number. Something like this:

```
for(int i=1; i<=288000; i++){
    square_number = i*i
//Agregar este número a la lista
}
```

While I was writing this piece of code a little ***eureka*** pass through my mind: ***"You only have to multiply each number by itself the first 288,000 times. You don't have to compare anything, yet.***

As this is an overall project to strenght my mind (math, C, programming, and english) I won't be deleting any of the toughts, so I can come back and follow and understand the path.

In theory, the first step is already done, but there's a little problem, we need to deal with structures so we can save the numbers. I'm thinking in a simple array. Arrays are so simple to manipulate in Python, but in C, no so much.
One of the problem I'm dealing right know is the last step, how I'm gonna sum the values from an Array? The other thing is how big it has to be?

So in order to solve this problems I'm thinking that this problem need to have at least one argument. The number that is asked, that **random number**.

Let's define some interesting things:

1. It's gonna have the main() function with one argument.
2. I'm gonna call this program: ***sumsqrnumb(number_requested)***

(I think I will resume the CS50 course from Harvard)

3. The argument ***number_requested*** is gonna be the one that defines two things: **a)** the size of the array and, **b)** the condition in the ***for*** loop.

Let's build it:

### First Iteration of the program:

```
#include <stdio.h>

int main(number_requested) {
    
}
```