
### ResNet  
shortcut-connection와 pre-activation 이슈

뭔가 수학에 기반한 원리가 아닌 여러 경우의 수로 성능을 돌려봤더니... ~ 이러한 경우가 잘 나온다는 논지......

### 참고  
http://openresearch.ai/t/identity-mappings-in-deep-residual-networks/47  
https://m.blog.naver.com/laonple/220793640991  
https://kangbk0120.github.io/articles/2018-01/identity-mapping-in-deep-resnet  

### Shortcut_Connection
Gradient가 잘 흐를 수 있도록 Connection을 Skip하는 것. 이전 Step의 Gradient를 좀 더 잘 흐르게 만드려는 Long Term Short Memory(LSTM) 철학과 본질적으로 비슷하다.
![fse3ntq](https://user-images.githubusercontent.com/28250401/50749995-c9f90000-1285-11e9-8430-cd8d76b7632e.png)  

### pre-Activation
addition 이후에 ReLU를 취하던 부분을 제거하여 activation에 의해 zero-out되는 element를 줄여두었다는 것이다.  
fully pre-Activation이 가장 효과가 좋으나, 이것은 깊은 레이어로 가야 제대로 효력을 낸다.  
![image](https://user-images.githubusercontent.com/28250401/50750156-dcc00480-1286-11e9-8451-782d01e3568e.png)
![image](https://user-images.githubusercontent.com/28250401/50750139-cc0f8e80-1286-11e9-926f-8329c9dd5bb7.png)

### BottleNeck
3*3 conv 2개를 사용하기보다 1*1 conv와 3*3 conv 다시 차원을 맞춰주기 위한 1*1 conv 구조를 사용하는 편이 연산에 쓰이는 파라미터 갯수가 줄어드므로 속도가 빠르다. 
![bottleneck](https://user-images.githubusercontent.com/15685053/50767215-5247c700-12bf-11e9-88a1-39769527e762.PNG)










참고 
https://m.blog.naver.com/PostView.nhn?blogId=laonple&logNo=220764986252&proxyReferer=https%3A%2F%2Fwww.google.com%2F
https://www.edwith.org/deeplearningchoi/lecture/15296/
해당강의.계산하는 과정 나옴 왜 파라미터 갯수가 적어지는지!! 
구글 인셉션 모델 참고...
https://norman3.github.io/papers/docs/google_inception.html
