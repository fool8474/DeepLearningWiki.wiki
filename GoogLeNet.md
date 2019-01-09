### 참고
[https://kangbk0120.github.io/articles/2018-01/inception-googlenet-review](https://kangbk0120.github.io/articles/2018-01/inception-googlenet-review)  
[http://blog.naver.com/laonple/220692793375](http://blog.naver.com/laonple/220692793375)   
[https://www.edwith.org/deeplearningai4/lecture/34925/](https://www.edwith.org/deeplearningai4/lecture/34925/)  
[https://norman3.github.io/papers/docs/google_inception.html](https://norman3.github.io/papers/docs/google_inception.html) Inception 버전별 특징이 나와있다. 정리가 잘 되어있음

### NIN
Network In Network. non-linear한 성질을 갖는 feature 추출에 어려움을 갖는 Convolutional layer. 따라서 local receptive field 안에서 좀 더 feature를 잘 추출해낼 수 있도록 micro neural network를 설계. MLP를 사용하여 feature의 추출을 한다.  
![image](https://user-images.githubusercontent.com/28250401/50816213-38f85680-1363-11e9-97e8-a4915a6fac1b.png)  
MLP는 convolution kernel보다 non-linear한 성질을 잘 활용할 수 있어 feature 추출 능력이 더 우수하다. 그리고 1x1 convolution을 활용해 feature-map을 줄일 수 있고 이것이 GoogLeNet에 사용된다.
CNN의 최종단에는 fully-connected neural network이 없는데, 이는 overfiting에 빠지게 할 수 있다. 그래서 dropout을 사용하는데, NIN은 그 대신 Global average pooling이 있고 이것만으로 classification을 수행 가능하기때문에 overfiting이 거의 일어나지 않는다.  

### 1x1 Convolution
간단히 말해, 채널 단위의 Pooling을 해주어 연산량을 줄여줄 수 있다. 이는 망이 더 깊어질 수 있는 여지도 생기게 한다. 1-layer fully-connected neural network라고도 하는데, 이는 1x1 conv가 fully-connected와 동일한 방식이기 때문이다.  
![image](https://user-images.githubusercontent.com/28250401/50816826-20893b80-1365-11e9-9e25-aeb0aa3ef273.png)  
c2개수 4, c3개수 2일때의 가정. 1x1 conv는 이와 같이 표현되고, 차원이 절감됨을 볼 수 있다. 이렇게 NIN의 MLP와 결합하게 되면 비선형적 함수를 더 잘 만들 수 있게 된다.  
 
### inception V3 -inceptionC
3단의 3*3을 7*7 한개로 분리할 수 있는데, 여기서 1*7 7*1 각각conv 연산시켜준다. 

https://laonple.blog.me/220710707354