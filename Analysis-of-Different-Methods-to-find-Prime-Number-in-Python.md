[Back](https://github.com/AdamCalleja/Project-Euler/wiki/Prime-Numbers)

# Analysis of Different Methods to find Prime Number in Python

### What is a Prime Number?

<details>
<summary>What is a prime number?</summary>
    - A prime number is a positive integer which is divisible only by itself and 1. 
</details>

<details>
<summary>What is a composite number?</summary>
    - A composite number is a number that has factors other than 1 and itself. 
</details>

<details>
<summary>Is the number 1 a prime number or a composite number?</summary>
    - The integer 1 is neither a prime number nor a composite number. 
</details>

### My Original Method

<details>
<summary>Why was my original method inefficient?</summary>
- My original method was inefficient because I went through all of the integers from 1 to the limit and I checked if each integer had any factors. I checked for the factors by iterating through all of the numbers from 1 to the integer. This is a very inefficient method. 
</details>

### Alternative Methods

<details>
<summary>What is a simple improvement that can be made to my original method?</summary>
- You can reduce the number of divisors that you check for. There is a fine line which acts as the mirror, where the factors are equal above and below the line. 
</details>

<details>
<summary>How does the improvement above make the function more efficient?</summary>
- This improvement makes the function more efficient because it halves the number of divisors that you have to iterate through. 
</details>

<details>
<summary>Where is this mirror line for factorisation?</summary>
- The mirror line is the square root of the number (or one above the square root if the number is a perfect square). 
</details>

<details>
<summary>Explain how you can make the function even more efficient:</summary>
- You can optimize the function further by instantly returning 'False' for all even numbers above 2. You can do this because all even numbers (apart from 2) are composite numbers (non-prime). As a result, there is no need to iterate through all of the divisors if it is an even number. <br />
- This will make the code more efficient since it will not iterate through the divisors of the even numbers. Instead it will just test if a number is even and, if it is, it will return False. 
</details>

### The Sieve Method

<details>
<summary>What does the sieve method do?</summary>
- The sieve method prints all the prime numbers smaller than or equal to a given number. 
</details>

<details>
<summary>What is an advantage of the sieve method?</summary>
- The sieve method is considered to be the most efficient method to generate all the primes smaller than a given number.
</details>

<details>
<summary>Can the sieve method be used to check if a particular number is prime?</summary>
- No.
</details>

### Reference

GeeksforGeeks (2021) *Analysis of Different Methods to find Prime Number in Python*. Available from: [https://www.geeksforgeeks.org/analysis-different-methods-find-prime-number-python/](https://www.geeksforgeeks.org/analysis-different-methods-find-prime-number-python/) [Accessed 11th April 2021]