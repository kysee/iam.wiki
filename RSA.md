<!--
\begin{split}
N &= p \cdot q \\
\varnothing(N) &= (p-1) \cdot (q-1) \\
\\
e &= \text{random number} \\
&(\because e \in \mathbb{Z}, e < \varnothing(N), e \text{ is coprime with } \varnothing(N)) \\
\\
d \cdot e &\equiv 1\pmod{\varnothing(N)} \\
d &\equiv e^{-1}\pmod{\varnothing(N)} \\
\end{split}
-->
For big prime number `p` and `q`,
<br>   
<img src="http://latex2png.com/pngs/09b3dc1a5a54302774468b1dc6bddd2a.png"/>  
<br>   
<br>   
  
- `e` is public key and `d` is private key.  
- To encrypt a number `m`, multiply it by itself `e` times.  
E(m) = m<sup>e</sup> (mod N) = C  
- To decrypt a number `c`, which is a encrypted number, multiply it by itself `d` times.  
D(C) = C<sup>d</sup> (mod N) = m