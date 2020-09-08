g<sub>1</sub>, g<sub>2</sub> &isin; &Gopf;  
P = g<sub>1</sub><sup>a1</sup>g<sub>2</sub><sup>a2</sup>  
L = g<sub>2</sub><sup>a1</sup>  
R = g<sub>1</sub><sup>a2</sup>  
  
  
P, L, R 값이 어떤 수 a1, a2 에 대하여 위와 같은 관계를 가짐을 P,L,R,g<sub>1</sub>,g<sub>2</sub> 만으로 증명 할 수 없음.  

  
<hr>

So...  

**g' = g<sub>1</sub><sup>x<sup>-1</sup></sup>g<sub>2</sub><sup>x</sup>** 이라 할 때,  
**P' = L<sup>x<sup>2</sup></sup> &sdot; P &sdot; R<sup>x<sup>-2</sup></sup> = (g')<sup>a1&sdot;x+a2&sdot;x<sup>-1</sup></sup>** 이므로, 

**P, L, R, &alpha;** (= a1&sdot;x + a2&sdot;x<sup>-1</sup>) 을 가지고,   

다음을 계산하여,   
  
P'<sub>1</sub> = L<sup>x<sup>2</sup></sup> &sdot; P &sdot; R<sup>x<sup>-2</sup></sup>  
P'<sub>2</sub> = (g')<sup>&alpha;</sup> (&because; &alpha; = a1&sdot;x + a2&sdot;x<sup>-1</sup>)  
  
**P'<sub>1</sub> = P'<sub>2</sub>** 이면  

P, L, R 이 위와 같은 관계를 갖게 하는 어떤 수 a1, a2 가 존재함이 증명 됨(?)  
&rArr;위와 같은 관계가 성립되도록 하는 임의의 수를 a1, a2 없이 만들어 내는 것은 불가능?

> 왜 g' 는 g<sub>1</sub><sup>x<sup>-1</sup></sup>g<sub>2</sub><sup>x</sup> 형태로 정의 되고,   
&alpha;는 a1&sdot;x + a2&sdot;x<sup>-1</sup> 로 정의 되었을까?  

(g')<sup>&alpha;</sup> 가 L<sup>x<sup>2</sup></sup> &sdot; P &sdot; R<sup>x<sup>-2</sup></sup> 와 같아 지도록 하기 위함.  
만일 g' 와 &alpha; 가 다른 형태를 띄게 되면 P' 도 위와 같은 형태가 아닌 다른 형태로 정의되어 서로 비교 되어 검증되어야 함.  
g' 의 정의에 따라 &alpha; 가 정의되고, 이 두 값에 따라 P' 형태로 정의됨.
<hr>

a1, a2 없이(모르고), 임의로 선택한 P, L, R 이 verifier 에 의하여 accept 되도록 하려면,  
(g')<sup>&alpha;</sup> = L<sup>x<sup>2</sup></sup> &sdot; P &sdot; R<sup>x<sup>-2</sup></sup> 가 되어야 하므로,  
  
&alpha; = log<sub>g'</sub>(L<sup>x<sup>2</sup></sup> &sdot; P &sdot; R<sup>x<sup>-2</sup></sup>)  
&nbsp;&nbsp;&nbsp;= log<sub>(g<sub>1</sub><sup>x<sup>-1</sup></sup>g<sub>2</sub><sup>x</sup>)</sub>(L<sup>x<sup>2</sup></sup> &sdot; P &sdot; R<sup>x<sup>-2</sup></sup>)  
  
를 만족하는 &alpha; 를 구해야 한다.