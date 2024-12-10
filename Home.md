Welcome to the Goldbach wiki!

## 1-Abstract
Using the well-known fact that every prime number, except $2$ and $3$, is adjacent to a multiple of $6$ ($p=6k \pm 1 $, where $p$ is prime and $k \ge 1$ is an integer), we have developed a simple and fast algorithm to identify the prime numbers that form the sum.

## 2- Introduction
Goldbach's Conjecture is as renowned as it is ancient. Although there is no definitive proof of its validity, brute-force calculations have been employed to support it . Our algorithm aims to make a modest contribution to this approach. It is important to note that we have not optimized our code, which leaves ample room for improvement in both the primality test and the algorithm itself.  We chose to keep the implementation simple to ensure that it can be understood even by undergraduate students.

## 3-Algorithm
The algorithm leverages a well-known result: for any prime number $p$, there exists an integer [k](https://oeis.org/A377540), where $k \ge 1$, such that $p = 6k \pm 1$. In other words, every prime number, except for $2$ and $3$, lies adjacent to a multiple of $6$.

Given any even number $N$, greater than $6$ (since $4 = 2+2$ and $6 = 3 +3$), we calculate the quotient $Q = N/6$ and search for each prime, $P$, that satisfies $P = 6 i \pm 1$, where, $i=1,...,Q$. If $P$ is prime, we then verify whether $F=N-P$ is also prime. If $F$ is prime, then $N = P + F$. If not, we increment 
$i$ and calculate the next possible value of $P$.

If the algorithm reaches $i= Q$ without finding both $P$ and $F$ as primes, it prints the message:
The number $N$ cannot be expressed as the sum of two prime numbers. In this case, you have just disproved the Goldbach's Conjecture. Congratulations! 

## Remark
	A periodic sequence derived from Goldbach prime numbers:
	\[
	a(n) \equiv a(n+3) \pmod{6},
	\]
	where \(n = 3, 4, 5, \ldots\) and 
	\[
	a(n) = q - 2p,
	\]
	with \(2n = p + q\), and \(p\) is the least prime such that \(q = 2n - p\) is also a prime number.


## 4-Conclusion
We have presented a novel approach to the problem of partitioning even numbers as the sum of two prime numbers. Although we are not specialists in number theory, we sincerely hope that our contribution may offer new insights into this nearly 300-year-old problem. Notably, the overwhelming occurrence of twin primes in our findings suggests a potential relationship between Goldbach's conjecture and the twin prime conjecture (the conjecture that there are infinitely many twin primes). 