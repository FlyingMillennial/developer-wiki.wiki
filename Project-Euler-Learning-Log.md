## Triangle Numbers
A triangle number is the addition equivalent of a factorial.  Any number that can be expressed as 1 + 2 + 3 + 4... is a triangle number.  The triangle number that is the sum of N integers can be calculated by:

`( N * (N + 1) ) / 2`

A neat property of triangle numbers is that any two consecutive triangle numbers are a perfect square.

## Distributive Property
Some grade-school math I had forgotten:

`x * (a + b + c) = xa + xb + xc`

## Finding factors quickly
Every factor of an integer N < √N has a paired factor > √N.  Consider the factor pairs for 100:

`1,100 | 2,50 | 4,25 | 5,20 | 10,10 (√100) | 20,5 | 25,4 | 50,2 | 100,1`

Notice that the pairs are identical above and below √100.  If we want to find all the factors of a VERY large number, we don't have to iterate over every integer value; just the integer values UP TO the √N (call those the 'small factors') then we can just calculate the rest (call those the 'big factors').  This cuts the execution time of finding all the factors of large numbers drastically.

This also leads to the interesting observation that only perfect squares have an odd number of factors.
