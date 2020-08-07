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

<img src="http://latex2png.com/pngs/0019e3b9082f710c6e755f82f25e45f2.png" width="300"/>
  
'e' is public key and 'd' is private key  
To encrypt a number m, multiply m by itself e times.  
To decrypt a number c, which was encrypted, multiply c by itself d times. 