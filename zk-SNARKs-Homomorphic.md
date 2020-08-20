> In general, two operations are homomorphic if you can exchange their order without affecting the result.  
> ...
> More formally: E(x)E(y) ≡ x<sup>e</sup>y<sup>e</sup> ≡ (xy)<sup>e</sup> ≡ E(xy) (mod n), or in words: The product of the encryption of two messages is equal to the encryption of the product of the messages.  
> [Source is here](https://blog.ethereum.org/2016/12/05/zksnarks-in-a-nutshell)

- Verifier 는 E(a), E(b), E(ab) 를 획득 한다.  
- Verifier 는 E(a)E(b) = E(ab) 가 성립하는지를 확인한다. 
- 이로서, Verifier 는 a, b 값은 모르지만,  
그리고 E(x) 가 어떻게 정의되었는지 구체적인 식은 모르지만,  
E(a), E(b) 는 올바르게 계산(?) 되었음이 증명(?) 된다.
