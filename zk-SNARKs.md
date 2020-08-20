> It's from https://blog.ethereum.org/2016/12/05/zksnarks-in-a-nutshell/

- t &centerdot; h = (v<sub>0</sub> + a<sub>1</sub>v<sub>1</sub> + ... + a<sub>m</sub>v<sub>m</sub>) (w<sub>0</sub> + b<sub>1</sub>w<sub>1</sub> + ... + b<sub>m</sub>w<sub>m</sub>)
- f: {(i, j) | 1 ≤ i ≤ n, j ∈ {0, 1}} → {1, …, m} restricts the values of a<sub>1</sub>,…,a<sub>m</sub>, b<sub>1</sub>,…,b<sub>m</sub>.

## Public Parameters
- E(s<sup>0</sup>), ..., E(s<sup>d</sup>), E(α s<sup>0</sup>), ..., E(α s<sup>d</sup>)
- E(t(s)), E(α t(s))
- E(v<sub>0</sub>(s)), ..., E(v<sub>m</sub>(s)), E(α &centerdot; v<sub>0</sub>(s)), ..., E(α &centerdot; v<sub>m</sub>(s))
- E(w<sub>0</sub>(s)), ..., E(w<sub>m</sub>(s)), E(α &centerdot; w<sub>0</sub>(s)), ..., E(α &centerdot; w<sub>m</sub>(s))

- E(γ), E(βv &centerdot; γ), E(βw &centerdot; γ),
- E(βv &centerdot; v<sub>1</sub>(s)), ..., E(βv &centerdot; v<sub>m</sub>(s))
- E(βw &centerdot; w<sub>1</sub>(s)), ..., E(βw &centerdot; w<sub>m</sub>(s))
- E(βv &centerdot; &centerdot; t(s)), E(βw &centerdot; t(s))

## Proof
- V<sub>free</sub> := E(v<sub>free</sub>(s)),   W := E(w(s)),   H := E(h(s)),
- V'<sub>free</sub> := E(α &centerdot; v<sub>free</sub>(s)),   W' := E(α &centerdot; w(s)),   H' := E(α &centerdot; h(s)),
- Y := E(βv &centerdot; v<sub>free</sub>(s) + βw &centerdot; w(s)))


## Notes

### Why are polynomials used ?

> the new protocol requires only one round and gives overwhelming confidence  
> (almost 100% assuming d is sufficiently smaller than the upper bound of the range) in the statement compared to the inefficient bit check protocol.  
[Source is here](https://medium.com/@imolfar/why-and-how-zk-snark-works-1-introduction-the-medium-of-a-proof-d946e931160)  
  
  
### Polynomial Identity check protocol

Prover 는 `p(x)` 를 알고 있다고 주장할 때,  
- Verifier 는 random number `r` 을 Prover 에게 전달.
- Prover 는 `p(r)`, `h(r)` 을 계산, Verifier 에게 전달.
- Verifier 는 자신이 직접 계산한 `t(r)` 과 수신한 p(r), h(r)을 가지고 `p(r) = t(r)⋅h(r)` 을 확인.  
Prover 의 `p(x)`는 `t(x)` **cofactors**로 포함하는 다항식임이 증명.  
  
### Polynomial Identity check protocol 의 문제점

- Prover may not know the claimed polynomial `p(x)` at all.  
He can calculate evaluation `t = t(r)`, select a random number `h` and set `p = t⋅h`,
which will be accepted by the verifier as valid, since equation holds.  
Prover는 `p(x)`를 몰라도, `t = t(r)`를 계산할 수 있다.  
그리고 random number `h`를 선택하고, `p = t⋅h`를 계산한다. 

- Because prover knows the random point `x = r`,
he can construct any polynomial which has one shared point at `r` with `t(r) ⋅ h(r)`.  
Prover 는 `r`, `h(x)`, `t(x)` 를 알고 있음으로 `p(r) = t(r) ⋅ h(r)`를 만족하는 다항식 `p(r)` 을 만들 수 있다.

- In the original statement, prover claims to know a polynomial of a particular degree,
in the current protocol there is no enforcement of degree.  
Hence prover can cheat by using a polynomial of higher degree which also satisfies the cofactors check.  
Prover 가 특정 차수의 다항식을 안다고 주장하지만,
현재 프로토콜에서는 해당 차수를 강제할 방법이 없다.  
이를 이용하여 Prover 는 `p(x)`로 아주 높은 차수의 방정식을 사용하여 (모든 cofactors 를 포함하는...)  

위와 같은 문제를 해결하기 위해 Blind Evaluation 을 사용.

### Homomorphic Encryption 을 사용하는 이유
- Polynomials check protocol 의 문제점은 Prover 가 `r` 을 알기 때문.
- Prover 에게 `r`을 알리지 않고도 polynomial evaluation 을 하기 위해서 Homomorphic Encryption 사용.

**Protocol**

- Verifier
  - 랜덤 값 `s` 선택
  - E(s<sup>0</sup>), E(s<sup>1</sup>), ... , E(s<sup>d</sup>) 계산 & 전달.  
E(x) = g<sup>x</sup> ==> E(s<sup>d</sup>) = g<sup>s<sup>d</sup></sup> (homomorphic encryption)  
Prover 는 암호화된 값으로 부터 `s` 값을 추출할 수 없음.

- Prover
  - p(x) = c<sub>3</sub>x<sup>3</sup> - c<sub>2</sub>x<sup>2</sup> + c<sub>0</sub> 일때,  
E(p(s)) 는,  
= E(c<sub>3</sub>s<sup>3</sup> - c<sub>2</sub>s<sup>2</sup> + c<sub>0</sub>)  
= g<sup>(c<sub>3</sub>&centerdot;s<sup>3</sup> - c<sub>2</sub>&centerdot;s<sup>2</sup> + c<sub>0</sub>&centerdot;s<sup>0</sup>)</sup>  
= (g<sup>s<sup>3</sup></sup>)<sup>c<sub>3</sub></sup> &centerdot; (g<sup>s<sup>2</sup></sup>)<sup>-c<sub>2</sub></sup> &centerdot; (g<sup>s<sup>0</sup></sup>)<sup>c<sub>0</sub></sup>  
= (E(s<sup>3</sup>))<sup>c<sub>3</sub></sup> &centerdot; (E(s<sup>2</sup>))<sup>-c<sub>2</sub></sup> &centerdot; (E(s<sup>0</sup>))<sup>c<sub>0</sub></sup>  
  
  - E(h(s)) 도 동일한 방법으로 계산
  - E(p(s)), E(h(s)) 전달

- Verifier
  - E(p(s)) = E(h(s))<sup>t(s)</sup> 확인.  
    g<sup>p(s)</sup> = (g<sup>h(s)</sup>)<sup>t(s)</sup> =  g<sup>h(s) &centerdot; t(s)</sup>
  - 위 수식을 통해 `p(s)` = `h(s)` &centerdot; `t(s)` 임을 확인.

**Problem**

- Prover 에게 Verifier 의 정보(r) 공개하지 않고도 polynomial evaluation 가능하게 되었으나, 
- 여전히 Prover 는 Verifier 가 제공한 값이 아닌 다른 방법으로 p' = h' &centerdot; t(s) 를 만족하는 값을 만들어 낼 수 있음.  

### Knowledge-of-Exponent Assumption
- Verifier 가 준 E(s<sup>0</sup>), E(s<sup>1</sup>), ... , E(s<sup>d</sup>) 사용을 강제 하기 위하여.