## TL;DR;

<!--
\begin{split}
N &= p \cdot q \\
\varnothing(N) &= (p-1) \cdot (q-1) \\
\\
e &= \text{random number} \text{   } (\because e \in \mathbb{Z}, e < \varnothing(N), e \text{ is coprime with } \varnothing(N)) \\
\\
d \cdot e &\equiv 1\pmod{\varnothing(N)} \\
d &\equiv e^{-1}\pmod{\varnothing(N)} \text{   } (\because e < d < \varnothing(N)) \\
\end{split}
-->
For big prime number `p` and `q`,
<br>   
<img src="http://latex2png.com/pngs/df871fd61271fc786e3c55ae3dfd42c5.png"/>  
<br>   
<br>   
  
- `e` is public key and `d` is private key.  
- To encrypt a number `m`, multiply it by itself `e` times.  
E(m) = m<sup>e</sup> (mod N) = C  
- To decrypt a number `c`, which is a encrypted number, multiply it by itself `d` times.  
D(C) = C<sup>d</sup> (mod N) = m  


## Example

```
p = 5, q = 11  
N = p * q = 55  
O(N) = (p-1) * (q-1) = 4 * 10 = 40   
  
e = 7  // e should be less than 40, coprime with 40, and in Z(integer).
  
e * d = 1 (mod O(N))  
7 * d = 1 (mod 40)  
d = 23 // it is modulo inverse for 7 (mod 40)
  
m = 12
E(12) = 12<sup>7</sup> = 23 (mod 55)  
D(23) = 23<sup>23</sup> = 12 (mod 55)
```