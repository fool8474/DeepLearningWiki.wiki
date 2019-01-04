# Optimizer에 관한 용어를 정리합니다.

### Gradient Vanishing
기울기가 너무 작아져 생기는 문제.  
[https://brunch.co.kr/@chris-song/39](https://brunch.co.kr/@chris-song/39)  

### Batch Nomalization
Weight에 따른 가중치의 변화를 줄이는것을 목표로. Internal Covariance Shift를 해결한다. 일반적으로 mean : 0, variance : 1로 사용. nomalization을 해준다. 결과적으로 Learning Rate의 상승, Initialization에 대한 고려점 삭제, Dropout의 필요성 삭제를 일궈내게 된다.  
[https://m.blog.naver.com/infoefficien/221122737854](https://m.blog.naver.com/infoefficien/221122737854)  
[https://shuuki4.wordpress.com/2016/01/13/batch-normalization-%EC%84%A4%EB%AA%85-%EB%B0%8F-%EA%B5%AC%ED%98%84/](https://shuuki4.wordpress.com/2016/01/13/batch-normalization-%EC%84%A4%EB%AA%85-%EB%B0%8F-%EA%B5%AC%ED%98%84/)  

### Why not using Sigmoid?
미분의 값이 (0,0.25]가 되는데, 차원이 깊어질수록 backProp에서 극단적으로 낮은 기울기를 가지게 되므로 Gradient Vanishing 발생.  
[https://brunch.co.kr/@chris-song/39](https://brunch.co.kr/@chris-song/39)  

### ReLU
Sigmoid와 다르게 값을 보존하나, 음수를 버리게 되는 문제가 발생하기도 한다. Gradient Vanishing 문제를 상당히 해결.  
[https://pytorch.org/docs/stable/nn.html](https://pytorch.org/docs/stable/nn.html)  
[https://brunch.co.kr/@chris-song/39](https://brunch.co.kr/@chris-song/39)  

### PReLU
ReLU를 보완. 음수를 적게나마 보존할 수 있도록 한다.  
[https://brunch.co.kr/@chris-song/39](https://brunch.co.kr/@chris-song/39)  

### Internal Covariance Shift
Network의 각 층이나 Activation마다 Input의 distribution이 달라지는 문제. Whitening의 필요. 그러나 이것의 효율이 나빠, Batch Normalization을 통해 해결하였다.  
[https://shuuki4.wordpress.com/2016/01/13/batch-normalization-%EC%84%A4%EB%AA%85-%EB%B0%8F-%EA%B5%AC%ED%98%84/](https://shuuki4.wordpress.com/2016/01/13/batch-normalization-%EC%84%A4%EB%AA%85-%EB%B0%8F-%EA%B5%AC%ED%98%84/)  

### Adagrad
지금까지 많이 변화하지 않은 변수들은 step size를 크게 하고, 많이 변화한 친구들은 step size를 작게하자. 각각의 변수마다 step size를 다르게 해서, 세밀한 조정이 필요한 애는 세밀하게, 아닌 애들은 빠르게 움직이도록 설정. 근데 제곱한 값을 넣어주기 때문에 step size가 너무 줄어들어, 거의 움직이지 않게 되는 문제도 있다.  
[http://shuuki4.github.io/deep%20learning/2016/05/20/Gradient-Descent-Algorithm-Overview.html](http://shuuki4.github.io/deep%20learning/2016/05/20/Gradient-Descent-Algorithm-Overview.html)  

### RMSProp
Adagrad의 단점을 해결하기 위해. G가 무한정 커지지 않으면서, 최근 변화량의 변수간 상대적인 크기 차이를 유지가 가능하다.  
[http://shuuki4.github.io/deep%20learning/2016/05/20/Gradient-Descent-Algorithm-Overview.html](http://shuuki4.github.io/deep%20learning/2016/05/20/Gradient-Descent-Algorithm-Overview.html) 

### Adam
RMSProp + Momentum. Momentum처럼 지금까지의 기울기 지수평균을 저장하고, RMSProp처럼 기울기의 제곱값의 지수평균을 저장한다.  
[http://shuuki4.github.io/deep%20learning/2016/05/20/Gradient-Descent-Algorithm-Overview.html](http://shuuki4.github.io/deep%20learning/2016/05/20/Gradient-Descent-Algorithm-Overview.html) 

그냥 Adam 쓰면 되지 않을까 싶은데요..  
  

