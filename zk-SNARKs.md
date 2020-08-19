> It's from https://blog.ethereum.org/2016/12/05/zksnarks-in-a-nutshell/

- t h = (v<sub>0</sub> + a<sub>1</sub>v<sub>1</sub> + ... + a<sub>m</sub>v<sub>m</sub>) (w<sub>0</sub> + b<sub>1</sub>w<sub>1</sub> + ... + b<sub>m</sub>w<sub>m</sub>)
- f: {(i, j) | 1 ≤ i ≤ n, j ∈ {0, 1}} → {1, …, m} restricts the values of a<sub>1</sub>,…,a<sub>m</sub>, b<sub>1</sub>,…,b<sub>m</sub>.

## Public Parameters
- E(s<sup>0</sup>), ..., E(s<sup>d</sup>), E(α s<sup>0</sup>), ..., E(α s<sup>d</sup>)
- E(t(s)), E(α t(s))
- E(v<sub>0</sub>(s)), ..., E(v<sub>m</sub>(s)), E(α v<sub>0</sub>(s)), ..., E(α v<sub>m</sub>(s))
- E(w<sub>0</sub>(s)), ..., E(w<sub>m</sub>(s)), E(α w<sub>0</sub>(s)), ..., E(α w<sub>m</sub>(s))

- E(γ), E(βv γ), E(βw γ),
- E(βv v<sub>1</sub>(s)), ..., E(βv v<sub>m</sub>(s))
- E(βw w<sub>1</sub>(s)), ..., E(βw w<sub>m</sub>(s))
- E(βv t(s)), E(βw t(s))

## Proof
- V<sub>free</sub> := E(v<sub>free</sub>(s)),   W := E(w(s)),   H := E(h(s)),
- V'<sub>free</sub> := E(α v<sub>free</sub>(s)),   W' := E(α w(s)),   H' := E(α h(s)),
- Y := E(βv v<sub>free</sub>(s) + βw w(s)))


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
He can calculate evaluation `t = t(r)`, select a random number h and set `p = t⋅h`,
which will be accepted by the verifier as valid, since equation holds.

- Because prover knows the random point `x = r`,
he can construct any polynomial which has one shared point at `r` with `t(r) ⋅ h(r)`.

- In the original statement, prover claims to know a polynomial of a particular degree,
in the current protocol there is no enforcement of degree.  
Hence prover can cheat by using a polynomial of higher degree which also satisfies the cofactors check.

위와 같은 문제를 해결하기 위해 Blind Evaluation 을 사용.