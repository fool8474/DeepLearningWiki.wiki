### Whitening  
input의 feature들을 uncorrelated하게, 각각의 Variance를 1로  

### Why not Using Whitening?  
Covariance matrix & inverse의 계산이 필요해 계산량이 많고, 일부 parameter들의 영향이 무시된다. (x=u+b)에서 b의 영향력이 사라짐.  

### Correlated  
상관되지 않음. 어떤 한 통계적 변인과 다른 여러 통계적 변인들이 공변하는 함수관계인것. x증가에 y가 영향을 받는다거나, 키와 발바닥 크기의 관계라던가.  

### Convariane  
2개의 확률 변수의 상관정도. 확률 변수 X의 증감에 따른 확률 변수 Y의 증감의 경향에 대한 측도. Cov(X,Y) = E(XY) - E(X)E(Y