### 참고
https://kangbk0120.github.io/articles/2018-01/inception-googlenet-review  
http://blog.naver.com/laonple/220692793375  
https://www.edwith.org/deeplearningai4/lecture/34925/  
https://laonple.blog.me/220710707354  
https://norman3.github.io/papers/docs/google_inception.html  Inception 버전별 특징이 나와있다. 정리가 잘 되어있음

### NIN
Network In Network. non-linear한 성질을 갖는 feature 추출에 어려움을 갖는 Convolutional layer. 따라서 local receptive field 안에서 좀 더 feature를 잘 추출해낼 수 있도록 micro neural network를 설계. MLP를 사용하여 feature의 추출을 한다.  
![image](https://user-images.githubusercontent.com/28250401/50816213-38f85680-1363-11e9-97e8-a4915a6fac1b.png)  
MLP는 convolution kernel보다 non-linear한 성질을 잘 활용할 수 있어 feature 추출 능력이 더 우수하다. 그리고 1x1 convolution을 활용해 feature-map을 줄일 수 있고 이것이 GoogLeNet에 사용된다.
CNN의 최종단에는 fully-connected neural network이 없는데, 이는 overfiting에 빠지게 할 수 있다. 그래서 dropout을 사용하는데, NIN은 그 대신 Global average pooling이 있고 이것만으로 classification을 수행 가능하기때문에 overfiting이 거의 일어나지 않는다.  

### 1x1 Convolution
간단히 말해, 채널 단위의 Pooling을 해주어 연산량을 줄여줄 수 있다. 이는 망이 더 깊어질 수 있는 여지도 생기게 한다. 1-layer fully-connected neural network라고도 하는데, 이는 1x1 conv가 fully-connected와 동일한 방식이기 때문이다.  
![image](https://user-images.githubusercontent.com/28250401/50816826-20893b80-1365-11e9-9e25-aeb0aa3ef273.png)  
c2개수 4, c3개수 2일때의 가정. 1x1 conv는 이와 같이 표현되고, 차원이 절감됨을 볼 수 있다. 이렇게 NIN의 MLP와 결합하게 되면 비선형적 함수를 더 잘 만들 수 있게 된다.  
 
### inception V1 (a.k.a googLeNet)
1x1Conv의 사용, GoogLeNet, 보조 분류기(Auxiliary Classifiers) 즉 softMax영역 3개를 둠(2개는 보조, 0.3의 비중을 가지고 있음, 테스트에선 미사용.)으로써 BackProp을 각자 수행, Gradient Vanishing을 방지. 기본적인 1x1 3x3, 5x5, max Pooling과 같은 inception의 요소들이 이용된다.  
![image](https://user-images.githubusercontent.com/28250401/50878849-f34b9480-141b-11e9-865b-4cfc7f33b383.png)  
  
### inception V2
더 작은 단위의 Conv를 사용. 5x5가 3x3 -> 3x3으로 나뉘고, nxn을 1xn -> nx1로 나누는 등 연산량을 줄이는 꼼수를 사용한다. 또한 보조 분류기(Auxiliary Classifiers)중 제일 하단의 분류기는 삭제하였다.  
![image](https://user-images.githubusercontent.com/28250401/50878990-93a1b900-141c-11e9-89a1-2ce0a3d91f4d.png)
![image](https://user-images.githubusercontent.com/28250401/50878951-6d7c1900-141c-11e9-8aa8-237dbdfeac5b.png)  

### inception V3
V2의 변형. 모델 구조는 바뀌지 않아 사실상 V2++라고 봐도 됨. 아래는 V2에 이것저것 한 것을 표로 정리한 것이다.  
![image](https://user-images.githubusercontent.com/28250401/50879034-c0ee6700-141c-11e9-96ee- ebf1988b2eeb.png)  
**RMSProp**은 Optimizer의 변경.  
**Label Smoothing**은 one-hot encoding이 아닌, 0인 레이블에 대해서도 작은 e의 값을 배분해 주는 것.  
**Factorized 7-7**은 conv 7x7레이어를 (3x3) - (3x3)으로 만들어 준 것.  
**BN-auxiliary**는 마지막 Fully Connected 레이어에 BN을 적용.  
  
그리고 이를 모두 적용한 것이 Inception V3이다.  

### inception V4 & inception Resnet
ResNet을 Inception에 붙이기 위한 시도. (ResNet은 위키의 ResNet 문서 참조)  
따라서 이것을 정의한 논문은 Inc V4, Inc-Resnet 모두 다루고 있다.  
아래는 Inception V4이다.  
![image](https://user-images.githubusercontent.com/28250401/50879173-5853ba00-141d-11e9-9fc4-f7f6a50abd16.png)  
그리고 이것은 Stem 영역이다.  
![image](https://user-images.githubusercontent.com/28250401/50879340-f051a380-141d-11e9-811d-b6b784a84e08.png)  
V4는 V3의 앞단을 수정하였고 (Stem 영역), 4,7,3 Incepction(A,B,C)는 입출력 크기의 변화가 없으며, 크기 변화는 Reduction-A,B에서 이뤄진다. 결국 새로운 지식보다는, 이것저것 V3에서 응용했다고 보면 될듯.  

그럼 Inception-Resnet은 뭐냐,  
Inception V3에 Resnet 적용 > Inception-Resnet v1  
Inception V4에 Resnet 적용 > Inception-Resnet v2  
이다.  

