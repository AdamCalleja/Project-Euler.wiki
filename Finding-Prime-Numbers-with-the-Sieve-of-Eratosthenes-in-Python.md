[Back](https://github.com/AdamCalleja/Project-Euler/wiki/Prime-Numbers)

# Finding Prime Numbers with the Sieve of Eratosthenes in Python

### Introduction

<details>
<summary>What is one of the main uses of prime numbers?</summary>
- Encryption
</details>

<details>
<summary>What is the Sieve of Eratosthenes?</summary>
- The Sieve of Eratosthenes is the best known and one of the most widely used methods for identifying prime numbers. 
</details>

### The Sieve of Eratosthenes

<details>
<summary>How does the Sieve of Eratosthenes work?</summary>
- You create a list of integers from 2 to the limit (the highest number you want to check), marking them all as prime. <br />
- Let **p** equal 2 (the smallest prime number). <br />
- Mark all multiples of **p** as composite (non-prime) but do not mark **p** as composite. <br />
- Set **p** to the next number marked as prime. </br>
- Repeat the steps above until all remaining numbers are composite. 
</details>

### Reference

Chris Webb (2020) _Finding Prime Numbers with the Sieve of Eratosthenes in Python_. Available from: [https://medium.com/explorations-in-python/finding-prime-numbers-with-the-sieve-of-eratosthenes-in-python-a1bc2fdbbf81](https://medium.com/explorations-in-python/finding-prime-numbers-with-the-sieve-of-eratosthenes-in-python-a1bc2fdbbf81) [Accessed 17th April 2021]

