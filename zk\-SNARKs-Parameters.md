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