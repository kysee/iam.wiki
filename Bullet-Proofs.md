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

> 왜 하필 g' 는 g<sub>1</sub><sup>x<sup>-1</sup></sup>g<sub>2</sub><sup>x</sup> 로 정의 되고,   
&alpha;는 a1&sdot;x + a2&sdot;x<sup>-1</sup> 로 정의 되었을까?  

(g')<sup>&alpha;</sup> 가 L<sup>x<sup>2</sup></sup> &sdot; P &sdot; R<sup>x<sup>-2</sup></sup> 와 같은지 여부를 통해 검증할 수 있도록 하기 위함. (두 값이 같아 지도록 정의한 것임).  
만일 g' 와 &alpha; 가 다르게 정의되면, 그에 따라 P' 도 변경 되어야 일치 여부를 비교할 수 있게 되고, 그래야 검증 가능한 것이 됨.  
즉, g', &alpha; 그리고 P' 가 위와 같다고 할 때, P' = (g')<sup>&alpha;</sup> 의 등식이 성립하게 되며, 역으로 이 등식의 성립 여부가 곧 검증 결과가 됨.  
g' 의 정의에 따라 &alpha; 가 정의되고, 이 두 값에 따라 P' 의 형태를 정의 할 수 있음.  
<hr>

a1, a2 없이(모르고), 임의로 선택한 P, L, R 이 verifier 에 의하여 accept 되도록 하려면,  
(g')<sup>&alpha;</sup> = L<sup>x<sup>2</sup></sup> &sdot; P &sdot; R<sup>x<sup>-2</sup></sup> 가 되어야 하므로,  
  
&alpha; = log<sub>g'</sub>(L<sup>x<sup>2</sup></sup> &sdot; P &sdot; R<sup>x<sup>-2</sup></sup>)  
&nbsp;&nbsp;&nbsp;= log<sub>(g<sub>1</sub><sup>x<sup>-1</sup></sup>g<sub>2</sub><sup>x</sup>)</sub>(L<sup>x<sup>2</sup></sup> &sdot; P &sdot; R<sup>x<sup>-2</sup></sup>)  
  
를 만족하는 &alpha; 를 구해야 한다.